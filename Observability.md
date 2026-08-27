# Observability

The library **never logs, emails, or alerts.** It reports what happened; you
decide what that means. This policy commonly ends up buried inside the
transport — an error-email call, a throttle to stop outages flooding the inbox,
a suppressed-failure counter — which makes the send path impossible to reuse
without inheriting somebody else's alerting.

## Registering an observer

```rust
use mdsmedia::Event;

let client = MdsClient::builder()
    .username("XXXXXX").api_key(&key).sender_id("SENDER")
    .slow_after(Duration::from_secs(5))
    .observer(|event: Event<'_>| match event {
        Event::Accepted { response, .. } => metrics.sent.inc(),
        Event::Retrying { provider, delay, .. } =>
            tracing::warn!(%provider, ?delay, "retrying"),
        Event::Slow { to, elapsed, .. } =>
            tracing::warn!(%to, ?elapsed, "slow delivery"),
        Event::Failed { error, .. } => alert(error),
        _ => {}
    })
    .build()?;
```

Any `Fn(Event<'_>) + Send + Sync + 'static` is an `Observer`. For shared state,
implement the trait on your own type and pass it with `shared_observer`:

```rust
let sink: Arc<dyn Observer> = Arc::new(my_metrics);
let a = MdsClient::builder().shared_observer(Arc::clone(&sink)) /* … */ .build()?;
let b = MdsClient::builder().shared_observer(Arc::clone(&sink)) /* … */ .build()?;
```

`Arc<T>` coerces to `Arc<dyn Observer>` when `T: Observer`, so one sink can
serve every client and the failover chain.

## Events

| Event | Fires | Fields |
|---|---|---|
| `Attempt` | Before each HTTP request | `provider`, `to`, `attempt` (1-based) |
| `Retrying` | A transient failure will be retried | `provider`, `to`, `attempt`, `delay`, `error` |
| `Accepted` | Gateway accepted the message | `provider`, `response` |
| `Failed` | Send failed, no further retries **on this provider** | `provider`, `to`, `error` |
| `Slow` | Success took longer than `slow_after` | `provider`, `to`, `elapsed` |
| `FailingOver` | Chain is moving to the next provider | `from`, `to_provider`, `to`, `error` |

Helpers: `event.provider()` and `event.is_problem()` (true for `Retrying`,
`Failed`, `Slow`, `FailingOver`).

## `Failed` fires once per send

Not once per attempt. A send configured with 3 retries that exhausts them emits
three `Attempt`, two `Retrying`, and exactly **one** `Failed`.

This matters. Emitting a terminal signal per *attempt* is what drives teams to
bolt a throttle onto their alerting: an outage multiplies every failure by the
retry count. One terminal event per send means your alert volume tracks
affected messages, not attempts.

With a `FailoverClient`, each provider emits its own `Failed` before the chain
moves on — so treat `AllProvidersFailed` at the call site as the send-level
verdict, and per-provider `Failed` as endpoint health.

## Do not block

Observers are invoked **inline on the send path**. Bump a counter, push to a
channel, emit a `tracing` event. Do not perform I/O, take a contended lock, or
call `block_on`. Slow work here directly slows every send.

```rust
// Good: hand off.
.observer(move |e: Event<'_>| { let _ = tx.try_send(e.into_owned_summary()); })

// Bad: I/O on the send path.
.observer(|e| { smtp.send(alert_email(e)); })
```

## Suggested signals

| Signal | Derived from | Why |
|---|---|---|
| Send success rate | `Accepted` vs `Failed` | Baseline health |
| Retry rate | `Retrying` / `Attempt` | Rising = gateway degrading before failures show |
| Failover rate | `FailingOver` | Primary degraded even while success rate looks fine |
| P99 latency | `Response::elapsed` | Includes retries, so it reflects real user wait |
| Slow count | `Slow` | Early warning ahead of timeouts |
| Fatal count | `Error::is_fatal()` | Credentials or config — page immediately |

The `FailingOver` rate is the one people forget. A chain that quietly serves
100% of traffic from the backup looks perfectly healthy on a success-rate
dashboard.

## Credentials in observer output

Errors reaching an observer have already had their URLs stripped — this gateway
takes `apikey` as a query parameter, so an unredacted transport error would
otherwise leak the key into whatever your observer writes to.
`Error::Transport` carries the host instead:

```
transport error contacting XXX.XXX.XXX.XXX after 583ms: error sending request
```

`MdsClient`'s own `Debug` also omits the key. Be careful with anything *you*
add to the log line.
