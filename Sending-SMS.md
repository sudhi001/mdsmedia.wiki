# Sending SMS

## One message

```rust
let resp = client.send("PHONE_NUMBER", "Your order has shipped.").await?;
```

## OTP from a DLT template

```rust
use mdsmedia::Template;

let tpl = Template::new("{#var#} is your verification code. Do not share it with anyone.");
let resp = client.send_otp("PHONE_NUMBER", "OTP_CODE", &tpl).await?;
```

Build the `Template` **once** and reuse it — it is just a wrapper over the
registered text, and constructing it per send needlessly clones a string on a
hot path.

### Multiple placeholders

Templates substitute `{#var#}` left to right:

```rust
let tpl = Template::new("{#var#} is your OTP, valid {#var#} minutes.");
assert_eq!(tpl.placeholders(), 2);
tpl.render(&["OTP_CODE", "5"]);
```

Surplus placeholders are left intact and surplus variables ignored, rather than
erroring. A partially-filled body is easier to spot in gateway logs than a send
that silently never happened.

## Per-message overrides

```rust
use mdsmedia::{Message, Route};

let msg = Message::new("PHONE_NUMBER", "text")
    .sender_id("OTHER")            // different approved header
    .route(Route::Promotional)     // different route
    .template_id("XXXXXXXXXXXXXXXXXXX")
    .reference("order-4471");      // your correlation tag, echoed back

client.send_message(msg).await?;
```

`reference` is opaque to the library and returned on `Response::reference`.
It exists because `send_many` completes out of order — without a tag, matching
results back to your own records means string-matching phone numbers.

## Batches

```rust
let messages: Vec<Message> = recipients.iter()
    .map(|to| Message::new(to, &body))
    .collect();

for (to, result) in client.send_many(messages).await {
    match result {
        Ok(r)  => tracing::info!(%to, id = ?r.message_id, "sent"),
        Err(e) => tracing::warn!(%to, %e, "failed"),
    }
}
```

Guarantees:

- **One outcome per input**, in **input order**, even though sends complete out
  of order.
- **Never short-circuits.** A malformed recipient fails locally, before any
  request, and its neighbours still go out.
- **Bounded in flight** — the client's `concurrency` (default 16), or per call:

```rust
client.send_many_with_concurrency(messages, 32).await
```

## Choosing a concurrency

The cap protects the *gateway*, not you. Connections are pooled and reused, so
the cost of a higher number is server-side. Start at the default and raise it
only if you have measured a need and know the account's rate limit. There is no
published limit — assume one exists.

## Cloning the client

`MdsClient` is `Clone + Send + Sync`. Clones share one connection pool and one
configuration, so cloning into tasks is the intended pattern:

```rust
let client = MdsClient::from_env()?;   // build once

for msg in stream {
    let client = client.clone();       // cheap: Arc bump
    tokio::spawn(async move { client.send_message(msg).await });
}
```

Building a client per send is the mistake to avoid — it discards the pool and
pays a fresh TLS handshake every time.

## What "success" means

```rust
pub struct Response {
    pub provider: String,        // which account accepted it
    pub message_id: Option<String>,
    pub to: String,              // normalized recipient
    pub status: u16,
    pub raw: String,             // verbatim gateway body
    pub elapsed: Duration,       // including retries
    pub attempts: u32,
    pub reference: Option<String>,
}
```

`Ok(_)` means **the gateway accepted the message**. It does not mean a handset
received it. Delivery is reported only via DLR callbacks, which this crate does
not cover.

`message_id` is `Option` because not every deployment returns one — some answer
`Submitted Successfully` with no id at all. That is still a success.

Message bodies are capped at `MAX_BODY_LEN` (1530 bytes, 10 GSM-7 parts) and
rejected locally above it.
