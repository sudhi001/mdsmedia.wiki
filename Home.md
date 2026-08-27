# mdsmedia

An **unofficial** async Rust client for the MDS Media (`mdssend.in`) SMS HTTP
gateway — the `api.php` endpoint used for OTP and transactional SMS in India,
including DLT `TID`/`PEID` parameters.

> ### ⚠️ Unofficial
> Not affiliated with, endorsed by, or supported by MDS Media. There is no
> published API specification for this gateway; everything documented here is
> derived from observing live traffic against real accounts. A deployment may
> answer in a shape this crate has not seen — `Response::raw` always carries
> the verbatim body for exactly that reason.
>
> **Verify against your own account before relying on it.**

## Start here

| Page | What it covers |
|---|---|
| [[Installation]] | Adding the crate, feature flags, MSRV |
| [[Configuration]] | Credentials, endpoints, DLT ids, number normalization |
| [[Sending SMS]] | Single sends, templates, batches, concurrency |
| [[Failover]] | Ordered failover across provider accounts |
| [[Observability]] | The `Observer` hook and what each event means |
| [[Error Handling]] | The error taxonomy and what to retry |
| [[Gateway Responses]] | What the gateway actually returns, and why it's tricky |
| [[CLI]] | The `mdsmedia` command-line tool |
| [[Troubleshooting]] | Symptoms → causes |

## Thirty-second version

```rust
use mdsmedia::{MdsClient, Template};

let client = MdsClient::builder()
    .username("XXXXXX")
    .api_key(std::env::var("MDS_API_KEY")?)
    .sender_id("SENDER")
    .default_country_code("XX")
    .build()?;

let tpl = Template::new("{#var#} is your verification code. Do not share it with anyone.");
let resp = client.send_otp("PHONE_NUMBER", "OTP_CODE", &tpl).await?;
println!("accepted: {:?}", resp.message_id);
```

## Why this exists

The gateway is a single GET endpoint, so most integrations are a hand-rolled
`format!` of a URL. That works until it doesn't:

- An unescaped `&`, `#` or `%` in a message body **silently truncates the SMS**.
- The gateway returns **HTTP 200** for `ERROR: Invalid API Key`.
- A **successful** send reports `Total Invalid Numbers : 0` — so a substring
  search for `"invalid"` marks every success as a failure.
- `reqwest` embeds the full request URL in transport errors, and this gateway
  takes `apikey` as a **query parameter** — so one logged error leaks the key.

Each of those is handled here and covered by a test. See
[[Gateway Responses]] for the details.

## Design stance

The library **never logs, emails, or alerts.** It reports what happened and
lets you decide. That policy commonly ends up buried inside the transport,
which makes the send path impossible to reuse without inheriting the alerting.
[[Observability]] is the seam.

"Accepted" means the *gateway* took the message — **not** that a handset
received it. Final delivery is reported only through DLR callbacks, which this
crate does not cover.
