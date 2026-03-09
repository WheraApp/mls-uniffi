# mls-uniffi

A Rust library that wraps [OpenMLS](https://github.com/openmls/openmls) (RFC 9420) and exposes a complete MLS API to **Kotlin** and **Swift** via [Mozilla UniFFI](https://github.com/mozilla/uniffi-rs).

Extracted from the production implementation powering [Whera](https://whera.app), a privacy-first location sharing app. A mobile developer integrates it without writing any Rust or implementing any cryptographic primitives.

## Features

- **Full MLS group lifecycle** — credential and KeyPackage generation, group creation and joining via Welcome messages, member add/remove, commit and proposal processing
- **Payload encryption** — XChaCha20-Poly1305 AEAD
- **Cross-compilation** — Android `.so` libraries (`arm64-v8a`, `armeabi-v7a`, `x86_64`) and an iOS `.xcframework`
- **Idiomatic bindings** — auto-generated Kotlin and Swift APIs via UniFFI

## License

Licensed under either of

- [Apache License, Version 2.0](LICENSE-APACHE)
- [MIT License](LICENSE-MIT)

at your option.
