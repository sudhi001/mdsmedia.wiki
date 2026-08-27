# Error Handling

## The taxonomy

| Variant | Meaning | Retryable | Fatal |
|---|---|:---:|:---:|
| `MissingConfig(field)` | Required field absent at build time | | ✅ |
| `InvalidBaseUrl` | `base_url` won't parse | | ✅ |
| `InvalidNumber` | Recipient failed local validation | | |
| `InvalidMessage` | Body empty or over `MAX_BODY_LEN` | | |
| `HttpClientBuild` | Underlying HTTP client failed to build | | ✅ |
| `Transport` | DNS, connect, TLS, timeout | ✅ | |
| `HttpStatus` | Non-2xx from the gateway | 429/5xx | 401/403 |
| `Rejected` | 2xx body signalling failure | | ✅ |
| `RetriesExhausted` | All attempts used | inherits | inherits |
| `AllProvidersFailed` | Every provider in a chain failed | if any | if all |

`Error` is `#[non_exhaustive]` — match with a `_` arm.

## Triage

```rust
match client.send(to, body).await {
    Ok(resp) => record_accepted(&resp),

    // Credentials, sender header, endpoint. A human must intervene;
    // retrying cannot help.
    Err(e) if e.is_fatal() => page_oncall(&e),

    // Transport, 429, 5xx. Re-queue.
    Err(e) if e.is_retryable() => enqueue_retry(to, body),

    // Bad recipient or body. Neither retrying nor paging helps —
    // this is a data problem.
    Err(e) => reject_permanently(&e),
}
```

Those three buckets are the point of the taxonomy. Substring-matching error
text (`strings.Contains(err, "timeout")`) is fragile and misclassifies: it
happily retries `Invalid API Key` forever because the message contains no
recognised token, and it treats a malformed phone number as a transient blip.

## Rejections are not retried

`Error::Rejected` means the gateway returned 2xx with a body signalling
failure — `ERROR: Invalid API Key`, `Insufficient Credits`, a non-zero
`Total Invalid Numbers`. That is the gateway's *considered answer*. Retrying
burns quota and delays the real fix, so the retry loop stops immediately
regardless of `RetryPolicy`.

`Rejected` carries both a parsed `reason` and the verbatim `raw` body.

## Validation happens first

`InvalidNumber` and `InvalidMessage` are raised **before any network call**, so
they cost nothing and can never be confused with a gateway failure. In a batch
they fail their own message and leave the rest untouched.

## Credentials are never in errors

This gateway takes `apikey` as a **query parameter**, and `reqwest` embeds the
full request URL in its error `Display`. Left alone, one logged transport
failure leaks the account key.

Every error is stripped of its URL before it escapes. `Error::Transport`
carries the host instead:

```
transport error contacting XXX.XXX.XXX.XXX after 583ms: error sending request
```

A test asserts the key appears in no error's `Display`, `Debug`, or source
chain. Note this protects *the library's* output — be careful with URLs you
construct or log yourself.

## Failure aggregates

```rust
Err(Error::AllProvidersFailed(failures)) => {
    for f in &failures {
        tracing::error!(provider = %f.provider, error = %f.error);
    }
}
```

Each provider's own error is kept. `is_retryable()` is true if any failed
transiently; `is_fatal()` only if all failed fatally — so a chain where the
primary has bad credentials but the backup merely timed out is correctly
treated as worth retrying, not worth paging.

## Source chains

Errors implement `std::error::Error` with `#[source]` wired through, so
`anyhow`, `eyre` and `tracing` render the full chain:

```
giving up after 3 attempt(s)
  caused by: transport error contacting XXX.XXX.XXX.XXX after 20s: operation timed out
```
