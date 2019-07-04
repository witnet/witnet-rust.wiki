Install these packages required to build Witnet-Rust in Ubuntu:

```sh
sudo apt install protobuf-compiler libssl-dev clang
```

- `libssl-dev` is required by [`openssl-sys`](https://crates.io/crates/openssl-sys) crate
- `clang` is required by [`librocksdb-sys`](https://crates.io/crates/librocksdb-sys) crate
- `protobuf-compiler` is required by [`protobuf`](https://crates.io/crates/protobuf) crate