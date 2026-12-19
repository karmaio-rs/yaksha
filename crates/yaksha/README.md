# yaksha

An HTTP client for the [karmaio](https://github.com/karmaio-rs/karmaio) completion-based runtime.

> **Status:** pre-alpha. The design is being settled and the client is not usable yet.

`yaksha` builds on [vakya](https://github.com/karmaio-rs/vakya), which handles HTTP framing. yaksha adds what sits around it: name resolution, connecting, TLS, proxies, connection pooling, redirects, timeouts, retries, and a typed request and response API.

## Design

- Futures are `!Send`, matching karmaio's thread-per-core, share-nothing model.
- Network I/O is completion-based with owned buffers.

## Feature flags

No features are enabled by default.

## License

Licensed under either the Apache License, Version 2.0 or the MIT License, at your option.
