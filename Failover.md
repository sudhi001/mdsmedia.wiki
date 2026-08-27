# Failover

## The problem

MDS accounts are commonly provisioned in pairs — a canonical HTTPS host plus a
dedicated IP over plain HTTP. Integrations typically select one at startup:

```go
if primary == "b" { use_b() } else { use_a() }
```

Two working accounts, one ever used. When the selected endpoint drops — and a
bare IP over plain HTTP has neither TLS nor DNS failover — **every** message
fails while a healthy account sits idle.

A tell-tale symptom: an error-notification throttle bolted onto the alerting
path. That exists because an outage floods the inbox with one alert per failed
message. It treats the symptom; the disease is having no fallback.

## The fix

```rust
use mdsmedia::{FailoverClient, MdsClient};

let primary = MdsClient::builder()
    .name("primary")
    .base_url("http://XXX.XXX.XXX.XXX/api.php")
    .username("XXXXXX").api_key(&key).sender_id("SENDER")
    .template_id("XXXXXXXXXXXXXXXXXXX")
    .build()?;

let backup = MdsClient::builder()
    .name("backup")                       // defaults to https://mdssend.in/api.php
    .username("XXXXXX").api_key(&key).sender_id("SENDER")
    .template_id("XXXXXXXXXXXXXXXXXXX")   // this account's own TID
    .build()?;

let client = FailoverClient::new(vec![primary, backup])?;

let resp = client.send_otp("PHONE_NUMBER", "OTP_CODE", &tpl).await?;
println!("served by {}", resp.provider);
```

Providers are tried in the order given. An empty chain is rejected at
construction — a chain with no providers can only ever fail, and failing at
startup beats failing in production.

## What triggers a switch

| Failure | Fails over? | Why |
|---|:---:|---|
| Transport (DNS, connect, TLS, timeout) | ✅ | The endpoint is unreachable; another may not be |
| HTTP 5xx / 429 | ✅ | Server-side; another account may be healthy |
| Gateway rejection (`ERROR: Invalid API Key`) | ✅ | Rejections are credential- or template-specific, and the next account has different ones |
| Retries exhausted | ✅ | Underlying cause was transient |
| `InvalidNumber` | ❌ | A malformed number is malformed everywhere |
| `InvalidMessage` | ❌ | An oversized body is oversized everywhere |
| `MissingConfig` | ❌ | Deterministic misconfiguration |

Not failing over on recipient and body problems matters: it avoids a wasted
round-trip and keeps the returned error precise instead of burying the real
cause inside an aggregate.

## When everything fails

```rust
match client.send(to, body).await {
    Err(Error::AllProvidersFailed(failures)) => {
        for f in &failures {
            eprintln!("{}: {}", f.provider, f.error);
        }
    }
    _ => {}
}
```

Each provider's own error is preserved rather than flattened to the last one —
"the backup timed out" alone hides that the primary rejected your credentials.

`is_retryable()` is true if **any** provider failed transiently (worth
re-queuing). `is_fatal()` is true only if **every** provider failed fatally
(genuinely worth paging).

## Batches

```rust
client.send_many(messages).await
```

Each message fails over independently. Concurrency comes from the primary's
setting, or pass it explicitly with `send_many_with_concurrency`.

## ⚠️ DLT templates must be registered on every account

Each account carries its **own** `TID`. A template registered only against the
primary will be accepted by the fallback's gateway and then **silently dropped
by the carrier**.

Set `template_id` per client, as above, and confirm both registrations before
relying on the chain. This is the most common way a failover setup looks
healthy in logs while delivering nothing.

## Watching hops

```rust
let client = FailoverClient::new(providers)?
    .observer(|event: Event<'_>| {
        if let Event::FailingOver { from, to_provider, error, .. } = event {
            tracing::warn!(%from, %to_provider, %error, "failing over");
        }
    });
```

A sustained rate of `FailingOver` means the primary is degraded even though
your success rate looks fine — worth alerting on. See [[Observability]].
