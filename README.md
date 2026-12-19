# yaksha

The HTTP client for the [karmaio](https://github.com/karmaio-rs/karmaio) ecosystem.

> **Status:** pre-alpha. The design is being settled; no client code exists yet.

yaksha is built on [vakya](https://github.com/karmaio-rs/vakya), karmaio's HTTP library. It speaks HTTP/1.1 first, with HTTP/2 to follow.

## Crates

| Crate | Purpose | Status |
|---|---|---|
| [`yaksha`](crates/yaksha) | The HTTP client library. | In progress |
| `yaksha-cli` | A command-line tool for making HTTP requests, built on `yaksha`. | Not started |

## License

Licensed under either the Apache License, Version 2.0 or the MIT License, at your option.
