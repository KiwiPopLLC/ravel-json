# Ravel JSON

A JSON adapter for [Ravel](https://github.com/KiwiPopLLC/ravel) in [Rattle](https://github.com/anthropics/rattle). Parse into a borrowed [Value](https://docs.rs/serde_json/latest/serde_json/value/enum.Value.html)-style view, deserialize typed data or write directly into caller storage. No runtime, allocator or network dependency.

## Read any JSON value

```rust
use ravel::Deserializer;
use ravel_json::{Document, parse_value, pointer};

fn active() -> bool {
    let mut doc = Document::<16, 64>::new();
    let data = b"{\"items\":[true,false]}";
    if let Err(_) = parse_value(data, 22, &mut doc) { return false; }
    let root = match doc.root() { Ok(v) => v, Err(_) => return false };
    let item = match pointer(&root, b"/items/0", 8) { Ok(v) => v, Err(_) => return false };
    match item.as_bool() { Ok(flag) => flag, Err(_) => false }
}
```

`parse_value(input, len, &mut doc)` requires one complete value and clears the document on failure. It accepts null, booleans, decimal numbers, strings, mixed arrays and objects at any level. Raw UTF-8 and escaped Unicode, including paired UTF-16 surrogates, decode to the same bytes. Decimal spelling is preserved exactly, including fractions, exponents and integers wider than 64 bits. Integer accessors reject fractional tokens and overflow. There is no binary floating-point conversion.

- `Document<E, B>` owns a tree. Allow one event per scalar or key and two per container, plus `B` bytes total for decoded strings, keys and number tokens. Parsing and serialization use iterative traversal. The parser needs an additional `E` flags and `B` scratch bytes. Size the arrays for the stack.
- `Value` is a borrowed view into a complete document. Use `get`, `get_index`, `children` or `pointer` to navigate. Pointers use slash-separated UTF-8 tokens, `~0` for tilde, `~1` for slash, and canonical decimal array indices. An empty pointer selects the root. Duplicate keys are preserved in order. Named lookup rejects ambiguous keys.
- `StreamDeserializer::new(input, len)` validates UTF-8 for a complete buffer. Each `next(&mut doc)` reads one whitespace-separated value, returning `Ok(false)` at EOF. `byte_offset()` includes consumed whitespace. After an error the cursor stops. Incremental network reads and mutable value editing are outside this API.

## Typed values and output

`from_slice(input, len, &mut doc)` and its alias `from_str` decode any `ravel::Deserialize` type. The typed result owns its data. `from_value` and `to_value` convert between a document and a typed value. The [compiled examples](tests/general.rt) include nested tuples, optional fields and tagged results. The [derived client example](tests/derive.rt) combines `#[derive(Serialize, Deserialize)]` with `ravel::record!` for field renaming, missing defaults and skipped local state.

Call `to_writer(&value, output)` or `to_writer_pretty` on any `ravel::Serialize` type, including a borrowed subtree. The aliases `to_string` and `to_string_pretty` use the same borrowed UTF-8 output arrays. Read only the first `n` bytes on `Ok(n)`. Discard partial output on error. Pretty output uses two spaces per level. `Serializer::new` and `Serializer::pretty` support direct event writes. Call `finish()` after writing one balanced value. A serializer uses one frame slot per output byte of capacity.

## Compatibility helpers

- `quote(input, len, output)` validates UTF-8 and writes a complete JSON string, including quotes.
- `parse`, `write`, `decode` and `encode` retain the original `ravel::Object` and `Encode`/`Decode` API for [small records](tests/main.rt). Only these helpers limit objects to eight distinct fields, 128-byte keys or string values, signed 32-bit integers and integer lists with up to 64 nested bracket or integer tokens.

## Errors

`Error` carries a `Kind` and a zero-based byte `offset` into the input, pointer or output. A truncated token points to EOF. A typed conversion error after parsing points to the end of the input. `Kind::Schema` preserves Ravel’s typed cause. An output capacity error points to the first byte that did not fit. Use `is_eof`, `is_data` and `is_syntax` to classify failures, or match `Kind::Capacity` separately.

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
