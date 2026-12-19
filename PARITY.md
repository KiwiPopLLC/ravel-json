# Compatibility with serde_json

[Reference source](https://github.com/serde-rs/json/tree/fb0e0849a5f39efdf2847519d762fd130ec9f290/src) · [Upstream tests](https://github.com/serde-rs/json/tree/fb0e0849a5f39efdf2847519d762fd130ec9f290/tests) · [Build and test](README.md#build-and-test)

## Working with JSON

| Workflow | Ravel JSON checks |
| --- | --- |
| Parse, serialize and reject incompatible typed inputs | [Typed records](tests/derive.rt), [buffers](tests/buffers.rt) |
| Report syntax reasons, lines and byte columns | [Diagnostics](tests/diagnostics.rt) |
| Preserve number tokens and distinguish numeric conversions | [Numbers](tests/numbers.rt) |
| Read successive values and preserve raw fragments | [Streams](tests/streams.rt), [Rokio integration](tests/rokio.rt) |
| Edit nested values and traverse ordered maps | [Edits](tests/edit.rt), [map entries](tests/map.rt) |

The closest comparison for map iteration is serde_json with
`preserve_order`. For retained decimal tokens, compare with
`arbitrary_precision`. These behaviors are independent in Rust.

Compared the document parser with serde_json on 16,678 inputs including
truncations, invalid UTF-8, malformed escapes, numbers, nested containers
and whitespace. Parse outcomes, syntax and EOF classifications, diagnostic
text and byte positions matched for that corpus.

## Remaining differences

* `Value` borrows a Ravel document. Mutable cursors operate on that
  storage. Keep the document alive and choose capacity for intermediate
  edits. Owned `Number` and map keys are limited to 128 bytes.
* `to_string` writes into a caller buffer and returns the length.
  `to_vec` produces a bounded buffer. A failed serialization may have
  written a prefix. Discard it on error.
* Error offsets are zero-based bytes. The parser also saves line and
  column on errors. Typed decoding happens after parsing the document,
  so a schema failure can point to the end of the input and omit the
  field path reported by Serde.

## Reproducing the checks

Follow the README for the manifests and any fixtures. The linked Rattle tests
exercise this port. The Rust links identify the reference behavior. The
self-hosted compiler's `--unproved` mode compiles these tests without
verifying source contracts. Run the resulting programs to check behavior.
