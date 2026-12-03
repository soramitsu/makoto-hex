# Hexadecimal encoding and decoding

Lowercase and uppercase hexadecimal encoding, mixed-case decoding and invalid-digit positions.

## Modules

- [hex](src/hex.spec.mkt) · [implementation](src/hex.mkt)

## Use with Kamotsu

This [Makoto](https://github.com/soramitsu/makoto) source library uses the package name `hex`. With a matching Kamotsu toolchain on your path, run these commands from a directory for sibling checkouts.

```sh
git clone https://github.com/soramitsu/makoto-hex.git hex
kamotsu --package hex check
kamotsu --package hex test
```

A sibling application can import the package from its `Kamotsu.toml`.

```toml
[dependencies]
hex = { path = "../hex" }
```

## License

[Apache License 2.0](LICENSE).
