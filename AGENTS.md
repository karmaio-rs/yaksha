# AGENTS.md - Developer Guidelines for yaksha

## Project Overview

yaksha is the HTTP client for the karmaio ecosystem. It plays the role reqwest plays for tokio and libcurl plays everywhere else, and a command-line tool built on it comes later.

yaksha is built on vakya, karmaio's HTTP library. vakya handles HTTP framing over connections it is given; yaksha owns everything around that: name resolution, connecting, TLS policy, proxies, pooling, redirects, timeouts, retries, and the request and response API.

yaksha is built for karmaio, a completion-based, thread-per-core, share-nothing runtime. Futures are `!Send` and I/O uses owned buffers (`BufResult`). Do not introduce runtime abstraction layers.

## Design Decisions

The research and the locked design decisions live in `docs/`. Locked decisions are numbered after the research question they answer (Y1, Y2, ...).

- Read the relevant decisions before changing anything they cover.
- Do not silently deviate from a locked decision. Raise the conflict instead.
- Treat anything not yet locked as open, and settle it before writing the code that depends on it.

## Project Layout

```
yaksha/
├── Cargo.toml             # workspace root
├── crates/
│   ├── yaksha/            # the client library
│   └── yaksha-cli/        # (later) the command-line tool
└── docs/                  # research and locked decisions
```

All crates are released together at the same version.

## Package Management, Build, Lint, and Test Commands

This is a multi-package cargo workspace. The standard cargo commands work.

- Format: `cargo fmt --all`
- Lint: `cargo clippy --workspace --all-targets --all-features -- -D warnings`
- Test: `cargo test --workspace --all-features`

Like samavaya and kavi, the workspace will patch `karmaio` (and `vakya`) to sibling checkouts (`[patch.crates-io]`), so yaksha can track unreleased changes. The patches are added together with the first code that depends on them.

## Design Principles

- Use the `http` crate's types (`Request`, `Response`, `Method`, `HeaderMap`, ...) and vakya's body types. Do not introduce duplicate message types without a clear need.
- Keep the public API protocol-neutral. HTTP/1 ships first and HTTP/2 follows, so nothing public may assume one exchange per connection.
- Keep buffering bounded and apply backpressure throughout.
- Never record secrets: credentials, cookies and URL paths or queries that may hold tokens stay out of errors, logs and traces unless the caller opts in.
- Pay for what you use: no features are enabled by default.

## Code Style Guidelines

### Naming Conventions

- **Traits**: `AsyncRead`, `Resolve`, `Connect` - PascalCase, descriptive
- **Structs/Enums**: `Client`, `Op<T>` - PascalCase
- **Functions/Methods**: `from_raw`, `send`, `run` - snake_case
- **Variables**: `conn`, `raw`, `buf` - snake_case
- **Constants**: SCREAMING_SNAKE_CASE
- **Generic Type Parameters**: Single uppercase letter `T`, `S`, `F`, `B`

In case the above guidelines don't cover something, default to standard rust conventions.

### Visibility

- Use `pub(crate)` for module-level public items
- Use `pub` only for truly public API
- Use `pub(super)` for parent-visible items
- Keep implementation details private

### Async/Await

- Use `async fn` for async functions instead of `impl Future`, including in traits
- Do not add `Send` or `Sync` bounds to futures, clients, connections or bodies. Error boxes may be `Send + Sync`
- Use karmaio's `Stream` trait for streams, not `futures_core::Stream`
- Use `.await` directly without additional wrapping

### Error Handling

- Use `std::io::Result<T>` for std I/O operations
- Use `(std::io::Result<T>, B)` tuples for buffer-based I/O operations (`BufResult`)
- Propagate errors with `?` operator
- Document error conditions in doc comments

### Unsafe Code

- `unsafe` is denied workspace-wide
- Any exception needs a scoped `#[allow(unsafe_code)]` and a `// SAFETY:` comment stating the invariants it relies on

### Traits and trait implementations

- Add comments to public traits and functions explaining purpose and contract
- Use `#[inline]` on simple trait implementations

### Documentation

- Use complete sentences in documentation
- Mark feature-gated items with `#[cfg_attr(docsrs, doc(cfg(feature = "...")))]`
- Do not cite `docs/` from rustdoc, READMEs or manifests

### Testing

- Use `#[test]` attribute for unit tests
- Group tests in the same module or in `tests/` directory
- Use descriptive test names: `test_name_describes_behavior`
- Cover cancellation: tests that drop futures mid-operation are first-class, since dropped I/O behaves differently on a completion runtime

### Module Organization

- Use `pub mod` for public modules
- Use `pub(crate) mod` for crate-internal modules
- Use `mod` for private modules
- Follow module hierarchy in file structure
  - Do not use the `mod.rs` file for the module entry point
  - Instead use a `<module>.rs` file in the parent module
