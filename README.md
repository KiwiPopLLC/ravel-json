# Ravel JSON

A JSON adapter for [Ravel](https://github.com/KiwiPopLLC/ravel) in [Rattle](https://github.com/anthropics/rattle). It reads and writes a bounded subset of JSON for typed records. It has no runtime or network dependency.

## API

- `decode(input, len)` parses one UTF-8 JSON object and calls the target type's `ravel::Decode` implementation.
- `encode(&record, output)` calls `ravel::Encode` and writes compact UTF-8 JSON in field insertion order.
- `parse(input, len)` and `write(&object, output)` operate directly on a `ravel::Object`.
- `quote(input, len, output)` validates UTF-8 and writes a complete JSON string with its surrounding quotes. This helper accepts any input length within the caller's array.

All buffers are borrowed byte arrays. Use only the first `n` output bytes on `Ok(n)`. Discard partial output on error. Decoded objects and records own their values. The [tests](tests/main.rt) use `ravel::Record` to exercise both directions.

## Supported values

One object can contain up to eight distinct keys. Values can be strings, signed 32-bit integers or nested arrays of integers. Each key and string occupies at most 128 UTF-8 bytes after unescaping. A list holds 64 tokens, one per integer or nested bracket, excluding the outer brackets. Parsing arrays uses an iterative loop. Nested objects, floating point numbers, exponents, booleans, null and arrays containing other value types are outside this first version.

Escaped Unicode, including UTF-16 surrogate pairs, and raw UTF-8 decode to the same bytes. Encoding preserves values and list nesting. Whitespace and escape spelling can change.

## Errors

`Error` carries a `Kind` and a zero-based byte `offset`. The parser checks the input bounds and UTF-8 before syntax. A truncated JSON token reports the end of the prefix, a duplicate field points to the second key, and a typed decoding error after parsing reports the end of the input. `Kind::Schema` preserves Ravel's typed cause. An output capacity error points to the first byte that did not fit.

## Reproduce the checks

Use Linux, Rustup, Git, Bash, GNU utilities, Python 3 and a C toolchain.
Keep [Ravel](https://github.com/KiwiPopLLC/ravel) in a sibling checkout named `ravel`. On ARM Linux install x86-64 QEMU user mode.
Use paths without whitespace. From this checkout, set up the sibling
Rattle tree once, then run the checks.

```bash
git clone https://github.com/anthropics/rattle.git ../rattle
git -C ../rattle checkout --detach 3237c1496bb7566637d2bacf51c67d8c984d4e56
rustup toolchain install nightly-2026-08-15 --profile minimal
(cd ../rattle/antt && cargo +nightly-2026-08-15 build --locked --release -p antt \
  --config profile.release.lto=false --config profile.release.codegen-units=16)
bash tools/test.sh ../rattle
```

The tests execute x86-64 Linux programs produced by Rattle Stage 0 with a
minimal bootstrap core. Stage 0 uses `--unproved` and does not verify source
contracts or borrows. Restrict this experiment to trusted local inputs.
