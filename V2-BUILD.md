# Halving V2 (X1 Mainnet)

This branch holds the V2 source of `halving_program` that is deployed on X1 Mainnet.

| Item | Value |
|---|---|
| Program ID | `6Bg1RuRv2yHxJbSodDMKH2dFbDQKGeZwKkDhzZxXQ7xc` |
| Deploy slot | 98110073 |
| sha256 of the built `target/deploy/halving_program.so` | `08394f291882ac087980ec95477883fbef2c976b15fd317569ce2eec395ad7c9` |
| Base commit | `039d853` (the previous version on `main`) |

The on-chain program data was read on 2026-12-12 and matches this sha256.

## Rebuild

Toolchain: Agave/Solana CLI 2.1.21, `cargo build-sbf` (platform-tools v1.43, rustc 1.79), using the committed `Cargo.lock`.

```
cargo build-sbf
sha256sum target/deploy/halving_program.so
```

Older documents in this repository (README, verification notes, any committed `.so` file) describe the earlier version.
