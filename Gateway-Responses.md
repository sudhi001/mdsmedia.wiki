# Gateway Responses

There is **no published specification** for this gateway. Everything on this
page was derived from observing live traffic. Deployments are inconsistent —
the same account can answer with a bare id, `id|number`, `ERROR: …`, JSON, or
HTML-ish markup.

`Response::raw` always carries the verbatim body, so nothing is lost when a
deployment does something new.

## A real success response

```
Message Submitted successfully<pre>msg-id : XXXXXXXXXXXXXXX<pre>Total Invalid Numbers : 0
```

Three things there break a naive parser. Each is covered by a regression test.

### 1. `<pre>` is a field separator

Not markup to render. Tags are flattened to newlines before parsing, so
`<pre>` and `<br>` both work as separators.

### 2. `Total Invalid Numbers : 0` contains the word "Invalid"

**On a successful send.** A substring search for `"invalid"` marks every
success as a failure — and because the message really was delivered, the
symptom is "my logs say failure but customers got the SMS", which is
miserable to debug.

Counters naming a failure mode are read as **numbers**:

- `Total Invalid Numbers : 0` → clean send
- `Total Invalid Numbers : 1` → **rejection** (for a single-recipient send,
  yours was the bad one)

### 3. `msg-id` is alphanumeric

Not numeric. Labelled ids (`msg-id`, `msgid`, `message id`, `id`) are taken
verbatim rather than pattern-matched, so short or mixed-case ids survive.

## Shapes that parse

| Body | `message_id` | Verdict |
|---|---|---|
| `Message Submitted successfully<pre>msg-id : ABC123<pre>Total Invalid Numbers : 0` | `ABC123` | accepted |
| `8812345\|919XXXXXXXXX` | `8812345` | accepted |
| `id=8812345` | `8812345` | accepted |
| `Message Submitted 8812345` | `8812345` | accepted |
| `Submitted Successfully` | `None` | accepted |
| `{"status":"success","message_id":"8812345"}` | `8812345` | accepted |
| `ERROR: Invalid API Key` | — | **rejected** |
| `Authentication Failed` | — | **rejected** |
| `Insufficient Credits` | — | **rejected** |
| `{"success":false,"message":"blocked"}` | — | **rejected** |
| *(empty)* | — | **rejected** |

An id containing a failure word (`ab12errorid99`) is **not** a rejection —
failure tokens must stand as their own word-ish fragment.

## Parsing order

1. **JSON**, if the body starts with `{` or `[` (requires the `json` feature).
   Reads `status`/`type`/`result` and `success`; extracts `message_id`,
   `messageId`, `msgid`, `id`, and friends.
2. **Flatten** HTML-ish tags to newlines.
3. **Per segment**: a failure-mode counter with a non-zero value is an
   immediate rejection; a zero counter is skipped as benign.
4. **Success markers** (`submitted successfully`, `sent successfully`,
   `success`, `msg-id`, `message id`) win over incidental failure words.
5. **Failure tokens** (`error`, `invalid`, `failed`, `failure`, `reject`,
   `insufficient`, `unauthor`, `not allowed`) — rejection if standalone.
6. Otherwise **accepted**, with a best-effort id.

Defaulting to accepted on an unrecognised 2xx body is deliberate. A false
"failure" on a delivered message triggers a resend — and duplicate OTPs are
worse than a missing log line.

## HTTP 200 means nothing

The gateway returns **200 for credential failures**. The body is the only
signal. Any integration that checks `resp.StatusCode == 200` and stops there
will record `Invalid API Key` as a successful send.

## Accepted ≠ delivered

`Ok(_)` means the gateway took the message. The carrier can still drop it —
most often for **DLT template mismatch**, where content doesn't match the
registered `TID`. The gateway accepts; the handset gets nothing; nothing in the
API response indicates a problem.

If sends "succeed" but nothing arrives, check DLT registration first. See
[[Troubleshooting]].

## When you hit an unknown shape

Please [open an issue](https://github.com/sudhi001/mdsmedia/issues) with the
verbatim `Response::raw`, **redacting credentials and phone numbers**. Since
there's no specification, observed samples are the only way this improves.
