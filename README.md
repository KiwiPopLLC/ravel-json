# Ravel JSON

> **Beta API · v0.1.0-preview.1** · [Install the libraries](https://github.com/KiwiPopLLC/raxum/tree/main/docs) · [Verification](CHANGELOG.md) · [Contribute](CONTRIBUTING.md) · [Security](SECURITY.md) · [Apache-2.0](LICENSE)

A JSON adapter for [Ravel](https://github.com/KiwiPopLLC/ravel) in [Rattle](https://github.com/anthropics/rattle). Parse into a borrowed [Value](https://docs.rs/serde_json/latest/serde_json/value/enum.Value.html)-style view, deserialize typed data or write directly into caller storage. The bounded APIs require no runtime, allocator or network dependency.

For generic field and element helpers, import `ravel::DeserializerExt` or `ravel::SerializerExt`. The typed writer helpers require droppable inputs.

## Dynamically allocated trees

Use the matching Ravel checkout with field adapters and flattened maps. `parse_dynamic(input, len)` returns an owned `DynamicDocument`
with growing node and scalar storage. Temporary storage grows with the
deepest container and the longest decoded string. Number tokens come
directly from the input. No input or scratch borrow survives parsing.

Use `parse_bytes(&[u8])` to parse a runtime-sized byte slice.
`from_bytes::<T>` and `from_str_dynamic::<T>` decode a typed value
from a byte slice or UTF-8 string. Both require exactly one JSON value.

```rattle
use ravel::Deserializer;
let doc = ravel_json::parse_dynamic(b"[1,true]", 8);
```

Call `root()` on the successful document and use `get`, `get_index`,
`get_entry` or `decode` on the borrowed `DynamicValue`. Lookup chooses the
last duplicate. Serialization and entry iteration preserve every occurrence.
`pointer_dynamic(&root, path, len)` follows RFC 6901 paths with the same
escaping, array-index checks and byte offsets as `pointer`. It keeps the
dynamic tree's last-key lookup behavior. Use `scalar_str()` on the result
to borrow decoded strings and exact number tokens. `to_bytes(&root)`
and `to_bytes_pretty(&root)` grow both output and container storage. Pretty output uses two spaces per nesting level.
Use `pointer_str(&root, path)` with a runtime `&str` and either view type.
The result borrows only the document. Ordinary segments borrow the path
during lookup. Escaped segments reuse growing scratch space. The array
and length APIs retain fixed scratch space. Import `ravel::BorrowedExt`
to decode a borrowed record from the result with `decode_borrowed()`.
See [pointer tests](tests/paths.rt) for error offsets and long paths.

See [the dynamic tests](tests/dynamic.rt) for large arrays and long strings.

`to_dynamic(&value)` and `from_dynamic(&doc)` convert typed data to and
from an owned tree. `from_slice_dynamic` accepts an input array and length.
`StreamDeserializer::next_dynamic` and `next_dynamic_as` consume one
whitespace-separated value with temporary scratch space per call.
A schema error consumes one value. Syntax errors terminate the stream.

Use `DynamicBatch::new(&doc)` to stage `add`, `replace`, `remove` and `set`.
The `set_str`, `add_str`, `remove_str` and `replace_str` methods take
runtime-sized UTF-8 paths. Each edit rebuilds the tree with growing storage
for ancestors and escaped segments. The last
matching member wins. Removing it can expose an earlier duplicate.
`finish()` returns a new document only if all edits succeeded. The source
stays intact. New values use the JSON convention of null for nonfinite floats.

Use `DynamicBatch::take_str` to extract an owned subtree and leave a null
at the same path. `take` accepts a byte array. Taking the empty path moves
out the whole tree. An invalid path invalidates the batch.

`sort_all_objects(&root)` takes either view and returns a new dynamic
document. `DynamicBatch::sort_all_objects()` stages the same operation.
It orders decoded keys by UTF-8 bytes, preserves the order of equal keys
and leaves array positions intact. The iterative traversal uses growing
storage for the open frames and a stable merge sort for each object.
See [value tests](tests/values.rt).

## Read any JSON value

```rattle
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

`parse_value(input, len, &mut doc)` requires one complete value and clears the document on failure. It accepts null, booleans, decimal numbers, strings, mixed arrays and objects at any level. Raw UTF-8 and escaped Unicode, including paired UTF-16 surrogates, decode to the same bytes. Decimal spelling is preserved exactly, including fractions, exponents and integers wider than 64 bits. Integer accessors reject fractional tokens and overflow. Read or write typed `i128`, `u128`, `f32` and `f64` values through the serialization traits.

- `Document<E, B>` owns a tree. Allow one event per scalar or key and two per container, plus `B` bytes total for decoded strings, keys and number tokens. Parsing and serialization use iterative traversal. The parser needs an additional `E` flags and `B` scratch bytes. Size the arrays for the stack.
- `Value` is a borrowed view into a complete document. Use `get`, `get_index`, `children` or `pointer` to navigate. Pointers use slash-separated UTF-8 tokens, `~0` for tilde, `~1` for slash, and canonical decimal array indices. An empty pointer selects the root. Duplicate keys are preserved in order. Named lookup rejects ambiguous keys.
- `StreamDeserializer::new(input, len)` validates UTF-8 for a complete buffer. Each `next(&mut doc)` reads one whitespace-separated value, returning `Ok(false)` at EOF. `byte_offset()` includes consumed whitespace. Use `next_as` for typed reads and `next_raw` for a borrowed fragment. After a typed mismatch you can continue from the next value. A syntax or capacity error stops the cursor.

## Build and edit

```rattle
use ravel_json::{Document, json, replace};

fn example() -> bool {
    let mut doc = Document::<32, 128>::new();
    let mut edited = Document::<32, 128>::new();
    let id = 15u32;
    let root = match json!(&mut doc, {
        "name": "Kiwi",
        "items": [true, null, 42, 3.125, id, (id + 2)],
    }) { Ok(v) => v, Err(_) => return false };
    match replace(&root, b"/items/1", 8, &(-8i32), &mut edited) {
        Ok(()) => true,
        Err(_) => false,
    }
}
```

`json!` accepts nested arrays and objects, string keys, JSON literal tokens, identifiers and parenthesized serializable expressions. Object keys can also be identifiers or parenthesized expressions that serialize as strings. Field access, method calls and arithmetic expressions work as values. Keep complex expressions parenthesized to reduce macro expansion depth. Each literal token has 256 bytes of scratch space. The result borrows the supplied document.

[Pointer edits](tests/edit.rt) build a new document in caller storage. The source stays available, and errors clear the destination. `replace` requires an existing member. `add` inserts before an array index, appends at `/-`, or writes an object member. It replaces an existing key and requires the parent to exist. `remove` deletes an existing member. Only `add` and `replace` accept an empty path to replace the root. These operations keep sibling order and reject ambiguous duplicate keys.

### Owned literals

`json_dynamic!({"scores": [1, 2, count + 1]})` returns
`Result<DynamicDocument, Error>` with the same expression syntax as
`json!`. Both macros encode nonfinite floats as JSON null. The dynamic
form grows token storage and owns the completed tree. A failed builder
returns the first error and discards the partial tree.

Decode an object into `ravel::DynamicMap<T>` for ordered, unique,
runtime-sized UTF-8 keys. Use `DynamicMap<DynamicDocument>` for mixed
value types. Typed maps reject duplicates. Dynamic tree lookup uses the
last occurrence. See the [long-key and literal tests](tests/maps.rt).

### Multiple edits

Use `Batch<E, B>` to stage updates without changing the original. It holds two documents and rebuilds the current tree once per edit. `set` creates missing object parents and converts null parents to objects. Array indices must already exist. `add` inserts or appends, and `remove` requires an existing target. Preserve the first returned error. After a failed operation the batch refuses further edits and `finish` returns an unbalanced schema error. Only a successful finish publishes the new document.

```rattle
use ravel_json::{Batch, Document, Error, Value};

fn annotate(value: &Value<'_, 48, 256>) -> Result<Document<48, 256>, Error> {
    let mut batch = match Batch::<48, 256>::new(value) { Ok(v) => v, Err(e) => return Err(e) };
    if let Err(e) = batch.set(b"/metadata/verified", &true) { return Err(e); }
    batch.finish()
}
```

## Typed values and output

These APIs require the matching Ravel revision with `OwnedValue` and forward traversal. The [parity tests](tests/parity.rt) exercise strict models, missing optionals, aliases, dynamic fields, computed keys and failed edits.

Use `OwnedValue<E, B>` in a derived struct to retain arbitrary JSON after reusing the parser document. Each field owns its own bounded document. `#[ravel(default)]` initializes it to null. Select a subtree with `lookup`, `pointer` or `get_index` and call `decode()` on the borrowed view to convert just that subtree. For strict inputs call `validate_unique()` on the root before decoding to reject duplicate keys anywhere, including ignored branches. Ordinary dynamic views preserve duplicates.


Import `ravel_json::embedded` and use `#[ravel(with = embedded)]` when
a field contains JSON encoded as a string. The adapter serializes the
field into compact JSON text and parses exactly one document on read.
It allocates temporary storage. Invalid inner syntax becomes a field
type mismatch. Use the ordinary parser directly if you need byte offsets
inside the string. The [adapter tests](tests/derive.rt) also show how
to collect extra fields into a flattened map.

`from_slice(input, len, &mut doc)` and its alias `from_str` decode any `ravel::Deserialize` type. The typed result owns its data. `from_value` and `to_value` convert between a document and a typed value. The [compiled examples](tests/general.rt) include nested tuples, optional fields and tagged results. The [derived client example](tests/derive.rt) combines `#[derive(Serialize, Deserialize)]` with `ravel::record!` for field renaming, missing defaults and skipped local state.

Call `to_writer(&value, output)` or `to_writer_pretty` on any `ravel::Serialize` type, including a borrowed subtree. The aliases `to_string` and `to_string_pretty` use the same borrowed UTF-8 output arrays. Read only the first `n` bytes on `Ok(n)`. Discard partial output on error. Pretty output uses two spaces per level. `Serializer::new` and `Serializer::pretty` support direct event writes. Call `finish()` after writing one balanced value. A serializer uses one frame slot per output byte of capacity.

### Typed object keys

Import `ravel_json::key_pairs` and apply `#[ravel(with = key_pairs)]`
to a `ravel::Growable<(K, V)>` field. The adapter represents the pairs
as an object, retaining the order and multiplicity of keys. String and
character keys use their ordinary spelling. Booleans use lowercase names.
Numeric keys must be valid decimal tokens and fit their declared type.
The numeric key adapter uses 128 bytes of scratch. Use string keys for
longer identifiers. A unit enum can opt in by implementing
`key_pairs::ObjectKey` with the default methods. Other JSON maps retain
the string-key rule. See [typed key tests](tests/keys.rt).

## Owned numbers and buffered I/O

For typed records with longer exact numbers, use `ExactNumber` with
`from_bytes` and `to_bytes`. It owns validated token bytes and preserves
the original exponent and fraction. A numeric conversion can still fail
if the target type cannot represent the value. `Number` remains the
fixed-capacity option.

`Number` is Ravel's owned decimal type. It stores up to 128 bytes of the
original token. Use `Number::from_str(b"3.140E-2")` or `value.as_number()`
for exact data. Serialization writes a number token with its original spelling.
Integer accessors and predicates check both range and integer syntax.
`Number::from_i128` and `Number::from_u128` preserve the full native range.

Use `Number::from_f32` or `Number::from_f64` for a finite floating-point
value. Its decimal significand is the shortest that preserves the bits,
including the sign of zero. `as_f32` and `as_f64` round directly to the
requested precision. Overflow produces a data error during typed decoding.
For exact spelling, construct a `Number` from the original token.

`Number` rejects infinities and NaNs. The JSON serializers map non-finite
float fields to `null` in both `to_writer` and `to_value`. Use a Ravel
checkout with binary floating-point support. The [number tests](tests/numbers.rt)
exercise derived records, document replay and special values.

```rattle
use ravel_json::{Buffer, Error, Number, to_vec};

fn example() -> Result<Buffer<64>, Error> {
    let record = (Number::from_u64(42), true);
    to_vec(&record)
}
```

`to_vec` and `to_vec_pretty` return an owned `Buffer<N>`. Choose its capacity
in the result type. Read only the first `len()` bytes of `bytes()`. Use
`into_parts()` to take the array and length or `write_to` to forward the
message to an `io::Write` sink. A failed write may have sent a prefix.

Implement `io::Read` for a synchronous source. Pass it to
`from_reader(&mut source, &mut bytes, &mut document)`. The reader consumes
through EOF, checks one extra byte when the array fills, and requires one
complete value. Use a bounded input or a source with a definite end.
Interrupted transfers retry. `Error::is_io()` and `Category::Io` identify
I/O failures. `Kind::Io(code)` preserves the signed code and the offset
counts bytes already transferred. See the [buffer tests](tests/buffers.rt).

### Direct output

`to_sink(&value, &mut writer)` writes to an `io::Write` sink in one pass.
It retains a 256-byte output chunk and a growing stack of open containers.
A successful call returns the encoded byte count. Interrupted writes retry,
short writes resume at the first unsent byte, and a zero write returns
`Io(-32)`. An I/O error offset counts only accepted bytes. A schema error
reports the encoding position. Either failure can leave a prefix in the sink.
Use `Buffer::<N>::new()` as a fixed sink when needed. A full buffer reports
`Io(-28)` on a further nonempty write.

`to_sink_pretty(&value, &mut writer, indent)`, `to_bytes_indented(&value, indent)`
and `Serializer::indented(&mut bytes, indent)` take a UTF-8 indentation
string containing spaces or tabs. Invalid indentation fails before output,
with the offset in the indentation string. Existing pretty functions use
two spaces. See [direct output tests](tests/sink.rt).

### Incremental input and growable output

`ReaderStream::new(reader)` owns a synchronous `io::Read` source. Call
`next(&mut bytes, &mut document)` or typed `next_as` repeatedly. Values
must be separated by JSON whitespace. Each call waits for a separator
or EOF and buffers one complete value, including its internal whitespace.
The cursor keeps up to 256 bytes of read-ahead. The entire stream can
exceed the caller buffer. Size it for the largest single encoded value,
or use `next_dynamic()` and `next_dynamic_as::<T>()` for growable records.
`from_reader_dynamic` reads to EOF and requires one value. These growable
paths depend on available memory. Use the bounded APIs for a fixed limit.
`byte_offset()` counts consumed bytes including the first separator.
I/O, syntax and capacity failures stop the cursor. Schema errors allow
the next read. Dropping the cursor discards unread buffered input.

`to_bytes(&value)` returns an owned `JsonBytes`. Borrow the UTF-8 output
with `as_bytes()` or `as_str()`. Call `write_to(&mut writer)` to send
it through `io::Write`. Short writes and interruptions are retried.
Errors carry the number of bytes accepted. Storage grows by doubling page mappings and is released
on drop. Frame storage grows with maximum nesting depth. Allocation
failure returns `Kind::Capacity`. Existing document
and fixed-buffer APIs keep their original limits.

## Borrow strings directly from the input

Use `from_str_borrowed`, `from_bytes_borrowed` or
`RawFragment::decode_borrowed` with `ravel::BorrowDeserialize`.

```rattle
#![dialect(Rust)]
use ravel::{BorrowDeserialize, String};

#[derive(BorrowDeserialize)]
struct Message<'a> {
    label: &'a str,
    notes: String,
}
```

An unescaped `label` points into the original input. JSON escapes change
the decoded bytes, so a borrowed string containing an escape returns
`Schema(TypeMismatch)`. Use an owned `String` for fields such as `notes`
that may need decoding. To borrow escaped text from decoded storage, use
`parse_bytes` followed by `root()?.decode_borrowed()` with the document
kept alive.

This path validates the full input, including ignored fields. It retains
no tree. Each requested child is scanned again, so repeated deep access
can be more expensive than parsing a document once. Scratch storage can
grow for nesting and escaped tokens. See [the borrowing tests](tests/borrow.rt)
for input identity, escaped keys, duplicate fields and exact error locations.

## Stream a runtime-sized byte slice

`ByteStream::new(&[u8])` validates the complete input as UTF-8. Mix
`next_raw()`, `next_dynamic()` and `next_as::<T>()` on the same cursor.
Strings and containers may be adjacent. Separate consecutive numbers and
literals with whitespace. After a schema failure the next value is available.
A syntax or allocation failure ends the stream. `byte_offset()` reports
the end of the last complete value, including trailing whitespace once
the cursor reaches EOF. `Error.offset` locates the failure.

`RawFragment::from_bytes` and `from_str` validate one exact fragment.
The bytes returned by `as_bytes()` borrow the input and can outlive the
stream. Use `Serializer::raw_fragment` to embed them unchanged or `decode`
for deferred typed reads. Raw validation builds no tree. It reuses growing
scratch space for nesting and escaped strings. For a single typed read
with field or element error context, use `from_bytes_detailed`.
See [runtime input tests](tests/runtime.rt).

## Preserve raw JSON

`OwnedRawValue::from_bytes` and `from_str` validate one document and own
the original spelling without surrounding whitespace. Use `from_value`
to serialize a typed value. `ReaderStream::next_raw()` returns an owned
fragment that survives later reads. Inspect it with `get()`, convert it
with `decode::<T>()`, or insert it unchanged with `Serializer::raw_owned`.
The reader temporarily holds the frame and a dynamic tree while validating
the fragment. See the [one-byte reader tests](tests/buffers.rt).

`from_raw` validates a complete input with a scratch document and returns a `RawValue` borrowing the original bytes. `to_raw_value` borrows a newly serialized output buffer. Use `get()` to borrow the original UTF-8 text, or `copy_to` or `Serializer::raw_value` to preserve internal whitespace and escape spelling while excluding surrounding whitespace. [The stream tests](tests/streams.rt) read a raw fragment, reuse the scratch document for typed values and embed the original fragment in an array.

## Compatibility helpers

- `quote(input, len, output)` validates UTF-8 and writes a complete JSON string, including quotes.
- `parse`, `write`, `decode` and `encode` retain the original `ravel::Object` and `Encode`/`Decode` API for [small records](tests/main.rt). Only these helpers limit objects to eight distinct fields, 128-byte keys or string values, signed 32-bit integers and integer lists with up to 64 nested bracket or integer tokens.

## Errors

`from_slice_detailed` adds the innermost available canonical field or sequence index and `ravel::Problem` to common schema failures. Match `Kind::Schema(ravel::Error::AtField(key, problem))` or `AtIndex`. Schema context is separate from byte offsets. The offset for typed errors remains the end of the input. Use `from_slice` to retain the original unannotated errors.

`Error` carries a `Kind` and a zero-based byte `offset` into the input, pointer or output. A truncated token points to EOF. A typed conversion error after parsing points to the end of the input. `Kind::Schema` preserves Ravel’s typed cause. An output capacity error points to the first byte that did not fit. Use `classify()` for the category or `location(input, len)` and `location_bytes(input)` for one-based lines and byte columns. For typed stream reads a schema error points to the next cursor position.

## Build and test

Use the self-hosted compiler from [Rattle 3237c1496](https://github.com/anthropics/rattle/tree/3237c1496bb7566637d2bacf51c67d8c984d4e56). Keep the upstream checkout named `rattle` beside `ravel` and `ravel-json`. The manifest uses the upstream standard core. Run the following from this repository for a quick test on x86-64 Linux.

```bash
mapfile -t inputs < <(sed 's/ /=/; s/ /,/g' crates)
rattle build --unproved --library-crates core --crate-name app --output ./test-app "${inputs[@]}" && ./test-app
```

### Proof scope

The fast test skips verification. A verified build must pass the contracts, theorem and typing steps for the libraries, then check the application's theorem and Linux verdict. Include [proofs/Lib.antt](proofs/Lib.antt) as `--antt Lib.antt=proofs/Lib.antt` in this library's theorem step. It selects the standard core tactic.

The crate root uses plain Rattle. Modules marked `#![dialect(Rust)]` use runtime bounds and arithmetic checks, and integer casts there can truncate. The proof covers safety under the declared contracts. It allows panics and does not establish complete format correctness. Run the test program as a separate behavior check.

The whole Ravel JSON library passes the theorem and typing steps with
`--max-type-depth 12` under the declared core and Ravel contracts. This
includes the dynamic reader, which uses Ravel's growable storage. Ravel's
allocator, raw pointers and slice construction still have open proof
obligations. These checks do not cover the application or Linux verdict.

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
