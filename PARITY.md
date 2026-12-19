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

Compared external, internal and adjacent tags with trailing untagged
variants against Serde and serde_json. All 945 decode and re-encode
outcomes matched, including rejection of unmatched inputs. The
[derive tests](tests/derive.rt) include examples of each representation.

The closest comparison for map iteration is serde_json with
`preserve_order`. For retained decimal tokens, compare with
`arbitrary_precision`. These behaviors are independent in Rust.

Compared the document parser with serde_json on 16,678 inputs including
truncations, invalid UTF-8, malformed escapes, numbers, nested containers
and whitespace. Parse outcomes, syntax and EOF classifications, diagnostic
text and byte positions matched for that corpus.

Compared 1,320 nested record and sequence cases against serde_json
with serde_path_to_error. Field paths and line and column matched for
the tested successes, wrong types, missing fields and integer overflows.

The [catch-all tests](tests/derive.rt) exercise
[Serde's unit fallback](https://github.com/serde-rs/serde/blob/0233d417233589e5429d6235cacdb93d738d543a/test_suite/tests/test_de.rs#L1731).
Across three tag representations, 1,269 JSON inputs matched Serde on
rejection or reserialized output. The macro rejects non-unit, non-final
and fully untagged uses of `other`. Combining it with a skip policy on
the same variant is unsupported.

[Borrowed records](tests/borrowed.rt) follow deserialization from
[`&serde_json::Value`](https://docs.rs/serde_json/latest/serde_json/value/enum.Value.html).
Compared 6,720 object and positional inputs for acceptance and serialized
output. Cases included long strings, escaped Unicode, embedded nulls,
borrowed byte strings, optional fields and integer range failures.
Another 5,581 cases matched Serde on renamed fields, aliases, strict
unknown-field handling, skipped fields, defaults and positional input.
The compiler rejected four lifetime violations for both a direct view
and a field decoded through an alias.
Borrowing starts after parsing into the document. Direct string slices
of the original encoded JSON are outside this API.

## Literal expressions

The [json! examples](https://github.com/serde-rs/json/blob/fb0e0849a5f39efdf2847519d762fd130ec9f290/src/macros.rs)
use indexed keys, comparisons and nested interpolation. With preserve_order,
2,048 cases matched byte for byte including duplicate keys, escaping,
non-ASCII text and evaluation order. Another 32 nested objects with
collisions, a 90-element array and a 310-byte string matched. The
[literal tests](tests/edit.rt) also cover capacity failures and nonfinite
floats. Use the matching Ravel revision with native string serialization
and `Document::deduplicate_keys()`.

[Custom field hooks](tests/derive.rt) follow Serde's
[annotation tests](https://github.com/serde-rs/serde/blob/0233d417233589e5429d6235cacdb93d738d543a/test_suite/tests/test_annotations.rs#L1080).
Across 1,593 JSON inputs the ports matched Rust's decode rejection,
encode rejection or exact output bytes. Cases included positional
records, aliases, unknown and duplicate fields, missing values, nulls
and integer boundaries. The comparison used a required one-based index,
a decode-only field and an encode-only field. The same cases passed
with standalone functions and with a nested `with` module plus qualified
paths for the two directional hooks.

## Standard core and bootstrap builds

The same library sources and test programs passed with both [the upstream
core](crates) and [the bootstrap core](crates-bootstrap). The standard
manifest needs the pinned Rattle checkout as a sibling. Rokio integrations
use Rokio's bootstrap core. The [lookup example](examples/lookup/main.rt) also passed with both manifests.
Both bootstrap cores rejected out-of-range
indexing, arithmetic overflow and division by zero in separate test processes.

The proof check on the expanded API is incomplete. The pinned compiler
checked the logic and the standard core contracts. The Ravel contracts
step stopped with SIGTRAP under a 14,500,000 KiB virtual memory limit
after earlier runs approached the machine's memory limit. This prevented
checking the Ravel and Ravel JSON theorems. The behavioral results here
carry no formal safety guarantee.

## Typed strings and field conversions

The [string tests](tests/string.rt) exercise `ravel::String<N>` with
caller-selected storage. The JSON adapter round-tripped an 8,192-byte
string and rejected the same input with one byte less space. The [derive
tests](tests/derive.rt) and JSON integration cover custom field conversions.
Across 890 newtype, tuple and enum inputs the adapter matched Serde's serialized
bytes or rejection stage, including missing defaults, alias collisions
and failed conversions.

## Remaining differences

* Field hooks cover owned named records, newtype structs, tuple structs and
  tuple variants of arity 2–16, and named variant fields. Newtype enum
  variants and borrowed derives lack field hooks. Paths use identifiers separated by `::`.
  The attribute accepts no quoted paths or generic arguments.

* `json!` takes caller storage and returns a result. Keys fit 256 bytes.
  Complex key expressions require parentheses. Mixed expressions can
  reach the compiler's macro depth limit. Numeric literals use Rattle's
  type inference and formatting. Use the parser to preserve token spelling.

* `Value` borrows a Ravel document. Mutable cursors operate on that
  storage. Keep the document alive and choose capacity for intermediate
  edits. Owned `Number` and map keys are limited to 128 bytes.
* `to_string` writes into a caller buffer and returns the length.
  `to_vec` produces a bounded buffer. A failed serialization may have
  written a prefix. Discard it on error.
* Error offsets are zero-based bytes. The parser also saves line and
  column on errors. Schema paths fit 128 bytes. Custom decoders can
  omit child locations. A syntax error later in a document can take
  precedence over a schema mismatch earlier in the input.

## Reproducing the checks

Follow the README for the manifests and any fixtures. The linked Rattle tests
exercise this port. The Rust links identify the reference behavior. The
self-hosted compiler's `--unproved` mode compiles these tests without
verifying source contracts. Run the resulting programs to check behavior.
