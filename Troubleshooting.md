# Troubleshooting

## The API says success but no SMS arrives

**By far the most common problem.** In order of likelihood:

### 1. DLT template mismatch

Indian carriers require transactional content to match a registered template
exactly. The **gateway accepts** the message and the **carrier drops it**.
Nothing in the API response indicates a problem.

- Confirm your body matches the registered template for your `TID`,
  character for character outside the `{#var#}` slots.
- Confirm `TID` and `PEID` are actually being sent — `--dry-run` shows the
  request.
- Using a [[Failover]] chain? Each account has its **own** `TID`. A template
  registered only on the primary is dropped when the fallback serves the send.

### 2. Promotional route + DND

`Route::Promotional` is DND-filtered. Most Indian mobile numbers are registered
on DND, so OTPs sent promotionally vanish silently. OTPs must use
`Route::Transactional`.

### 3. Unapproved sender header

`sender_id` must be a DLT-approved 6-character header for your entity. An
unapproved header is often accepted and then dropped.

## Every message reports failure but customers receive them

Your parser is substring-matching. A **successful** response contains:

```
Message Submitted successfully<pre>msg-id : …<pre>Total Invalid Numbers : 0
```

The word "Invalid" appears on success. See [[Gateway Responses]] — this crate
reads the counter as a number.

## `Error::Rejected: ERROR: Invalid API Key`

`is_fatal()` is true. Check, in order:

1. `MDS_API_KEY` actually reached the process (`mdsmedia check` shows the
   masked tail — verify the last four characters).
2. The key matches the **endpoint**. Paired accounts often have separate
   credentials; pointing one account's key at the other's URL fails this way.
3. No stray whitespace or quotes. `--env-file` strips surrounding quotes; a
   shell export may not.

## `Error::InvalidNumber: must be 10-15 digits after normalization`

Raised **before** any network call. Debug without sending:

```bash
mdsmedia --env-file mds.env normalize "your-number-here"
```

Usual causes: `default_country_code` applied twice (it isn't — a leading `+`
or `00` suppresses it), a leading `0` on a local number pushing it to 11
digits, or a non-digit character that isn't a recognised separator.

## Message truncated at `&` or `%`

Not this library — it percent-encodes every parameter. If you see this,
something upstream is building the URL by hand, or a proxy is rewriting the
query string. Compare `--dry-run` output against what the gateway received.

## Timeouts under load

1. Raise `concurrency` only if you know the account's rate limit. There is no
   published limit; assume one exists.
2. Check whether you're building a client per send — that discards the
   connection pool and pays a TLS handshake every time. Build once, clone.
3. Watch `Event::Slow` before timeouts start: rising slow counts are the early
   warning.

## Failover never triggers

- `InvalidNumber` and `InvalidMessage` deliberately do **not** fail over —
  they fail identically everywhere. Check the error variant.
- Confirm the chain order with `client.provider_names()`.
- Use `--trace`, or an observer on `Event::FailingOver`, to see hops.

## Failover triggers constantly

Your primary is degraded even if the overall success rate looks fine. Alert on
the `FailingOver` rate — a chain silently serving all traffic from the backup
looks perfectly healthy on a success-rate dashboard.

## API key appearing in logs

This gateway takes `apikey` as a **query parameter**. This crate strips URLs
from its own errors, but check:

- Anything logging a URL you built yourself
- Reverse-proxy or load-balancer access logs
- Shell history from CLI invocations passing `--api-key`

Prefer `--env-file` or environment variables over the `--api-key` flag; the
flag lands in shell history and in `ps` output.

## `cargo build` fails on TLS

Enabling both `rustls-tls` and `native-tls` compiles but ships two TLS stacks.
If `native-tls` fails to build, you're missing OpenSSL headers — use the
default `rustls-tls` instead, which links no system library.

## Still stuck

[Open an issue](https://github.com/sudhi001/mdsmedia/issues) with:

- The verbatim `Response::raw`, **credentials and phone numbers redacted**
- The error's `Debug` output
- Feature flags in use

Response shapes this crate mis-parses are especially useful — there's no
specification, so observed samples are the only way it improves.
