# Installation

## As a library

```toml
[dependencies]
mdsmedia = { git = "https://github.com/sudhi001/mdsmedia", tag = "v0.1.0" }
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

Pin the tag. The gateway has no published specification, so parsing may need to
change as new response shapes are observed; tracking `main` means those changes
arrive unannounced.

## Minimum supported Rust version

**1.75.** Enforced by `rust-version` in `Cargo.toml`, so an older toolchain
fails at resolve time with a clear message rather than a confusing type error.

## Feature flags

| feature | default | effect |
|---|:---:|---|
| `rustls-tls` | ✅ | TLS via rustls — no OpenSSL to link or ship |
| `native-tls` | | TLS via the platform stack instead |
| `json` | ✅ | parse JSON gateway responses as well as plain text |
| `serde` | | `Serialize`/`Deserialize` on `Config` and `Response` |
| `blocking` | | `blocking::BlockingMdsClient` for callers with no runtime |
| `cli` | | the `mdsmedia` command-line tool |

Pick **exactly one** TLS backend. Enabling both compiles, but you ship two TLS
stacks for no benefit.

### Minimal build

To drop JSON parsing (plain-text responses only):

```toml
mdsmedia = { git = "...", default-features = false, features = ["rustls-tls"] }
```

### Platform TLS

On a host that already links OpenSSL and where you want one TLS stack:

```toml
mdsmedia = { git = "...", default-features = false, features = ["native-tls", "json"] }
```

## Dependencies

The library pulls `reqwest`, `tokio` (time only), `futures-util`, `thiserror`
and `url`. `clap` is CLI-only. `serde` / `serde_json` are optional.

Retry jitter uses an inlined splitmix64 rather than depending on `rand` — one
fewer crate for a few lines of arithmetic.

`#![forbid(unsafe_code)]`.

## The CLI

```bash
cargo install --git https://github.com/sudhi001/mdsmedia --tag v0.1.0 --features cli
```

Or grab a prebuilt binary from
[Releases](https://github.com/sudhi001/mdsmedia/releases). Only macOS arm64 is
published; build from source elsewhere.

## Building from a clone

```bash
git clone https://github.com/sudhi001/mdsmedia
cd mdsmedia
cargo test --all-features      # 54 tests
cargo clippy --all-features --all-targets
cargo build --release --features cli
```

Integration tests run against an in-process mock gateway (`wiremock`) and need
no network access or credentials.
