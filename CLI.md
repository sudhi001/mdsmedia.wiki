# CLI

```bash
cargo install --git https://github.com/sudhi001/mdsmedia --tag v0.1.0 --features cli
```

Exit code is **0 only if every message was accepted**, so it drops into CI and
health checks directly.

## Credentials

From `MDS_*` environment variables, a `--env-file`, or flags. Real environment
variables win over the file, so an exported secret is never clobbered by a
checked-in default.

`mds.env`:

```
MDS_USERNAME=XXXXXX
MDS_API_KEY=...
MDS_SENDER_ID=SENDER
MDS_ROUTE=TRANS
MDS_TEMPLATE_ID=XXXXXXXXXXXXXXXXXXX
MDS_ENTITY_ID=XXXXXXXXXXXXXXXXXXX
MDS_COUNTRY_CODE=XX
# Optional — omit for https://mdssend.in/api.php
# MDS_BASE_URL=http://XXX.XXX.XXX.XXX/api.php
```

`.env` and `*.env` are gitignored in this repo. Keep yours out of version
control too.

## Commands

### `check` — validate without sending

```bash
mdsmedia --env-file mds.env check
```

```
configuration OK
  base_url     https://mdssend.in/api.php  (default)
  username     XXXXXX
  api_key      ********_KEY
  sender_id    SENDER
  route        TRANS
```

The API key is masked to its last four characters — enough to tell two accounts
apart, not enough to use. Touches no network.

### `normalize` — check numbers without sending

```bash
mdsmedia --env-file mds.env normalize PHONE_NUMBER "+XX XXXXX-XXXXX" TOO_SHORT
```

Runs through a real client, so it exercises exactly the path a send would.
Non-zero exit if any number is invalid — useful for validating an import file
before a campaign.

### `send` — literal text

```bash
mdsmedia --env-file mds.env send -t PHONE_NUMBER -m "Your order has shipped."
mdsmedia --env-file mds.env send -t A,B,C -m "Hello" -c 4
```

### `otp` — render a DLT template

```bash
mdsmedia --env-file mds.env otp --to PHONE_NUMBER --code OTP_CODE \
  --template "{#var#} is your verification code. Do not share it with anyone."
```

### `bulk` — one body to a file of numbers

```bash
mdsmedia --env-file mds.env bulk -f numbers.txt -m "Maintenance tonight" -c 16
```

Blank lines and `#` comments are skipped.

## Flags

| flag | effect |
|---|---|
| `--dry-run` | Build the request and print it; contact nothing |
| `--trace` | Print attempts, retries, slow sends, failover hops to **stderr** |
| `--json` | One JSON object per result on stdout |
| `--quiet` | Suppress progress; results only |
| `--fallback-url URL` | Add a fallback provider (see below) |
| `--timeout SECS` | Per-attempt timeout (default 20) |
| `--retries N` | Retries after the first attempt (default 3) |
| `--env-file PATH` | Load `KEY=VALUE` lines before reading the environment |

Short forms: `-t` to, `-m` message, `-c` concurrency, `-o` OTP code, `-f` file.
`-m -` reads the body from **stdin**, so text with quotes, `&` or newlines needs
no shell escaping:

```bash
echo "Pay & save 10% #now" | mdsmedia --env-file mds.env send -t PHONE_NUMBER -m -
```

## Dry run first

```bash
mdsmedia --env-file mds.env --dry-run otp --to PHONE_NUMBER --code OTP_CODE
```

```
endpoint: https://mdssend.in/api.php
DRY RUN  PHONE_NUMBER -> 91XXXXXXXXXX
  body (48 bytes): OTP_CODE is your verification code. …
```

Confirms the endpoint, how the number normalizes, and the exact body — without
spending a credit or messaging a real handset.

## Failover

```bash
mdsmedia --env-file mds.env \
  --fallback-url https://mdssend.in/api.php --trace \
  otp --to PHONE_NUMBER --code OTP_CODE
```

The fallback reuses the same credentials, which suits paired accounts differing
only by URL and DLT template id. Override the fallback's template with
`--fallback-template-id`.

`--trace` goes to stderr, leaving stdout parseable:

```
sending 1 message(s) at concurrency 8 via primary -> fallback...
  [primary] attempt 1 -> 91XXXXXXXXXX
  [primary] attempt 1 failed (transport error contacting …); retrying in 191ms
  [primary] -> [fallback]: giving up after 2 attempt(s): …
  [fallback] attempt 1 -> 91XXXXXXXXXX
OK    91XXXXXXXXXX  via=fallback  id=XXXXXXXXXXXXXXX  89ms  attempt(s)=1
```

## Scripting

```bash
mdsmedia --env-file mds.env --json send -t A,B -m "Hello" \
  | jq -r 'select(.ok == false) | .to'
```

Result objects carry `ok`, `to`, `provider`, `message_id`, `status`,
`attempts`, `elapsed_ms`, `raw`, and on failure `error`, `retryable`, `fatal`.

## Health check

```bash
mdsmedia --env-file mds.env check || exit 1
```

Validates credentials with no network call and no cost. For an end-to-end
check, `--dry-run` a send — still free, and it exercises normalization.
