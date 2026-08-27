# Configuration

## The three required fields

Only `username`, `api_key`, and `sender_id` are required. Everything else has a
working default.

```rust
let client = MdsClient::builder()
    .username("XXXXXX")
    .api_key(std::env::var("MDS_API_KEY")?)
    .sender_id("SENDER")
    .build()?;
```

Missing credentials fail at `build()` — not at first send — so a
misconfiguration surfaces at startup rather than at 3am.

## Full builder

```rust
let client = MdsClient::builder()
    .name("primary")                          // label in events and Response::provider
    .username("XXXXXX")
    .api_key(&key)
    .sender_id("SENDER")
    .route(Route::Transactional)
    .template_id("XXXXXXXXXXXXXXXXXXX")       // DLT TID
    .entity_id("XXXXXXXXXXXXXXXXXXX")         // DLT PEID
    .default_country_code("XX")
    .base_url("https://mdssend.in/api.php")   // optional, this is the default
    .timeout(Duration::from_secs(20))
    .connect_timeout(Duration::from_secs(10))
    .concurrency(16)
    .slow_after(Duration::from_secs(5))
    .retry(RetryPolicy::default())
    .build()?;
```

## From the environment

```rust
let client = MdsClient::from_env()?;
```

| variable | required |
|---|---|
| `MDS_USERNAME`, `MDS_API_KEY`, `MDS_SENDER_ID` | yes |
| `MDS_BASE_URL` | no — defaults to `https://mdssend.in/api.php` |
| `MDS_ROUTE`, `MDS_TEMPLATE_ID`, `MDS_ENTITY_ID`, `MDS_COUNTRY_CODE` | no |

## The endpoint

`base_url` defaults to `mdsmedia::DEFAULT_BASE_URL` — `https://mdssend.in/api.php`,
the canonical host.

Accounts provisioned on a **dedicated IP** must set it explicitly. Those
endpoints are plain HTTP and account-specific, which is precisely why they are
not the default:

```rust
.base_url("http://XXX.XXX.XXX.XXX/api.php")
```

`Config::effective_base_url()` reports what will actually be called. A blank or
whitespace-only value falls back to the default rather than failing to parse.

## Routes

| variant | wire value | use |
|---|---|---|
| `Route::Transactional` | `TRANS` | OTP and service messages. **Not DND-filtered.** |
| `Route::Promotional` | `PROMO` | Marketing. DND-filtered — never use for OTPs. |
| `Route::Custom(String)` | as given | Any other route your account is provisioned for. |

`Route::from("trans")`, `"TRANS"`, `"Transactional"` all resolve to
`Transactional`; unrecognised values become `Custom`, so a route your account
has but this crate doesn't know still works.

## DLT: TID and PEID

Indian operators require transactional SMS to match a registered template.

- **`template_id`** (`TID`) — the registered template
- **`entity_id`** (`PEID`) — your principal entity

Content that doesn't match the registered template is **accepted by the
gateway and then dropped by the carrier**. The gateway will return success.
This is the single most common cause of "the API said OK but nothing arrived".

`TID` can be overridden per message; `PEID` is account-level.

## Number normalization

```rust
config.normalize("PHONE_NUMBER")?   // -> digits only, country code applied
```

The rules:

1. Separators `+ - space ( ) .` are stripped. Any other non-digit is an error.
2. A leading `+` or `00` marks the number as already carrying a country code.
3. `default_country_code` is prepended to bare local numbers only — never to a
   number that already starts with it, and never when `+`/`00` was present.
4. The result must be **10–15 digits**, or `Error::InvalidNumber`.

Validation happens **before any network call**, so a malformed recipient costs
nothing and cannot be mistaken for a gateway failure.

Check a list without sending:

```bash
mdsmedia normalize PHONE_NUMBER "+XX XXXXX-XXXXX" TOO_SHORT
```

## Loading from a config file

With the `serde` feature, `Config` deserializes directly:

```rust
let config: Config = serde_yaml::from_str(&yaml)?;
let client = MdsClient::from_config(config)?;
```

Only the three credential fields need to be present; `base_url` and `route`
default.

## Retry policy

```rust
RetryPolicy {
    max_retries: 3,
    initial_backoff: Duration::from_millis(200),
    max_backoff: Duration::from_secs(5),
    multiplier_pct: 200,   // double each attempt
    jitter_pct: 25,        // ±25%
}
```

`RetryPolicy::none()` disables retrying.

Jitter is derived from the recipient number, so it differs between recipients
(a fleet tripping on the same gateway blip won't retry in lockstep) but is
reproducible for a given one.

**Gateway rejections are never retried** regardless of policy — retrying
`Invalid API Key` only burns quota. See [[Error Handling]].
