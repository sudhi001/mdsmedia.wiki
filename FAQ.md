# FAQ

### Is this official?

**No.** It is not affiliated with, endorsed by, or supported by MDS Media. The
name describes the gateway it talks to. Report problems to
[the author](https://github.com/sudhi001/mdsmedia/issues), never to MDS Media.

### Where is the API specification?

There isn't one. Behaviour here is derived from observing live traffic. That's
why `Response::raw` always keeps the verbatim body, and why the parser defaults
to *accepted* on an unrecognised 2xx body.

### Does `Ok(_)` mean the SMS was delivered?

No. It means the **gateway accepted** it. Carriers can still drop a message —
most often for DLT template mismatch. Final delivery is reported only via DLR
callbacks, which this crate does not cover.

### Why is `message_id` an `Option`?

Some deployments answer `Submitted Successfully` with no id. That is still a
success, so the id is optional rather than forcing a fake value or a false
failure.

### Can I use this without an async runtime?

Yes — enable the `blocking` feature:

```rust
use mdsmedia::blocking::BlockingMdsClient;
let client = BlockingMdsClient::from_env()?;
client.send("PHONE_NUMBER", "hello")?;
```

`send_many` still runs concurrently inside the wrapper's own runtime.

### Do I need `base_url`?

No. It defaults to `https://mdssend.in/api.php`. Set it only for a
dedicated-IP or staging endpoint.

### Why isn't the dedicated IP the default?

Those endpoints are **account-specific and plain HTTP** — no TLS, no DNS
failover. Defaulting to one would silently downgrade everyone else's security.

### Is it safe to clone the client?

Yes, and it's the intended pattern. `MdsClient` is `Clone + Send + Sync` over an
`Arc`; clones share one connection pool. Building a client per send is the
mistake — it discards the pool and re-handshakes TLS every time.

### Will retrying a failed OTP send a duplicate?

Possibly. A `Transport` error means the request may or may not have reached the
gateway. There is no idempotency key in this API. For OTPs the usual answer is
to accept the risk (a duplicate OTP is a minor annoyance) — but do not blindly
retry billable bulk sends on transport errors without deduplicating.

### Why aren't gateway rejections retried?

A rejection is the gateway's considered answer. Retrying `Invalid API Key` or
`Insufficient Credits` burns quota and delays the real fix.

### Can I send to non-Indian numbers?

The transport is agnostic — set `default_country_code` appropriately or pass
numbers in `+` form. Whether your **account** is provisioned for international
delivery is a question for MDS Media.

### Is there a rate limit?

None is published. Assume one exists. `concurrency` bounds in-flight sends;
start at the default of 16.

### Why `XXXXXX` everywhere in the docs?

Deliberate. No real credentials, phone numbers, endpoints, or DLT ids appear
anywhere in this documentation — every value is a placeholder and none will
work as-is.

### How do I contribute a response shape?

[Open an issue](https://github.com/sudhi001/mdsmedia/issues) with the verbatim
`Response::raw`, credentials and phone numbers redacted. Since there's no
specification, observed samples are how the parser improves.

### What's the license?

MIT © 2026 Sudhi S. Provided as-is, without warranty.
