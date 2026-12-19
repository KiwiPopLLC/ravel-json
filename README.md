# Ravel JSON

A JSON adapter for [Ravel](https://github.com/KiwiPopLLC/ravel) in [Rattle](https://github.com/anthropics/rattle). Parse into a borrowed [Value](https://docs.rs/serde_json/latest/serde_json/value/enum.Value.html)-style view, deserialize typed data or write directly into caller storage. No runtime, allocator or network dependency.

[serde_json compatibility and remaining differences](PARITY.md)

For generic field and element helpers, import `ravel::DeserializerExt` or `ravel::SerializerExt`. The typed writer helpers require droppable inputs.

## Read any JSON value

```rattle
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

`parse_value(input, len, &mut doc)` requires one complete value and clears the document on failure. It accepts null, booleans, decimal numbers, strings, mixed arrays and objects at any level. Raw UTF-8 and escaped Unicode, including paired UTF-16 surrogates, decode to the same bytes. Decimal spelling is preserved exactly, including fractions, exponents and integers wider than 64 bits. Integer accessors reject fractional tokens and overflow.

Call `Value::get`, `get_index` and scalar accessors directly. They return
`Result` so callers can distinguish type errors, range errors and missing keys.
As in serde_json with `arbitrary_precision`, `is_f64()` requires a fraction
or exponent and a finite conversion. It reads the full document token,
even beyond the 128-byte capacity of an owned `Number`. `as_f64()` also
accepts integer tokens. `Number::as_str()` copies the preserved spelling
into a Ravel `Text`, including exponent case and signs. Read or write typed `i128`, `u128`, `f32` and `f64` values through the serialization traits.

- `Document<E, B>` owns a tree. Allow one event per scalar or key and two per container, plus `B` bytes total for decoded strings, keys and number tokens. Parsing and serialization use iterative traversal. The parser needs an additional `E` flags and `B` scratch bytes. Size the arrays for the stack.
- `Value` is a borrowed view into a complete document. Use `get`, `get_index`, `children` or `pointer` to navigate. Pointers use slash-separated UTF-8 tokens, `~0` for tilde, `~1` for slash, and canonical decimal array indices. An empty pointer selects the root. Duplicate keys are preserved in order. Named lookup rejects ambiguous keys.
- `StreamDeserializer::new(input, len)` checks the buffer length. The parser validates UTF-8 when it reaches the end of each string, so valid earlier values remain readable even if a later string contains invalid bytes. Each `next(&mut doc)` reads one value, including adjacent objects, arrays and strings, returning `Ok(false)` at EOF. `byte_offset()` includes consumed whitespace. Use `next_as` for typed reads and `next_raw` for a borrowed fragment. After a typed mismatch you can continue from the next value. A syntax or capacity error stops the cursor.

## Build and edit

```rattle
use ravel_json::{Document, json, replace};

fn example() -> bool {
    let mut doc = Document::<32, 128>::new();
    let mut edited = Document::<32, 128>::new();
    let id = 15u32;
    let root = match json!(&mut doc, {
        "name": "Kiwi",
        "items": [true, null, 42, 3.125, id, id + 2],
    }) { Ok(v) => v, Err(_) => return false };
    match replace(&root, b"/items/1", 8, &(-8i32), &mut edited) {
        Ok(()) => true,
        Err(_) => false,
    }
}
```

`json!` accepts nested arrays and objects, typed literals and serializable
expressions. For example, `json!(&mut doc, {names[0]: names[1], "ok": code == 200})`
can use an array of native strings. Parenthesize complex key expressions.
Keys have 256 bytes of scratch space. Native string values use the document's
byte capacity. Expressions run once in order and stop on a builder error.
A repeated key keeps its first position and last value. Size the document
for all entries before duplicate removal. The result borrows the document.

Parsing with `parse_value` retains duplicates for schema and ambiguity
checks. Call `doc.deduplicate_keys()` explicitly to apply the literal policy
to parsed input.

Use `pointer_mut(&mut doc, b"/items/1", 8)` to borrow an existing slot
exclusively. The path is resolved once. An empty pointer selects the root.
The returned `ValueMut` offers `get()`, `replace(&item)`, `take()` and
`sort_all_objects()`. Taking a subtree returns an independent document of
the same capacity and leaves JSON null in its place. Sorting affects only
the selected subtree. Use `get_mut(b"key", 3)` and `get_index_mut(i)` for
shorter child borrows. Keys passed directly need no pointer escaping.

```rattle
fn append(doc: &mut ravel_json::Document<48, 128>) -> bool {
    let mut items = match ravel_json::pointer_mut(doc, b"/items", 6) {
        Ok(v) => v, Err(_) => return false,
    };
    let mut array = match items.as_array_mut() {
        core::option::Option::Some(a) => a, core::option::Option::None => return false,
    };
    match array.push(&42u32) { Ok(()) => true, Err(_) => false }
}
```

- `as_array_mut()` offers `get_mut`, `insert`, `push`, `pop`, `remove`,
  `swap_remove` and `clear`. Insertion at the end is valid. Removal
  requires an existing index. Popping an empty array returns `Ok(None)`.
- `as_object_mut()` offers `get_mut`, `insert`, `shift_insert`, `remove`,
  `swap_remove`, `shift_remove`, `retain`, `sort_keys` and `clear`.
  Pass keys as an array and used length. As with serde_json's
  `preserve_order`, `remove` swaps the final entry into the gap.
  `shift_remove` keeps the other keys in order. `retain` takes a function
  pointer receiving borrowed, read-only key and value views. Named edits
  reject ambiguous duplicate keys.
- Removed and replaced members are returned as owned documents by the
  container methods. Both views expose `len` and `is_empty`. Rattle
  reports invalid indices and capacity failures through `Result`.

Edits rebuild packed storage and commit only on success. Allow stack
space for temporary documents of the same capacity, including the selected
container, replacement or removed member and the rebuilt tree. Sorts
operate in place. See the [nested edit tests](tests/edit.rt).

[Pointer edits](tests/edit.rt) build a new document in caller storage. The source stays available, and errors clear the destination. `replace` requires an existing member. `add` inserts before an array index, appends at `/-`, or writes an object member. It replaces an existing key and requires the parent to exist. `remove` deletes an existing member. Only `add` and `replace` accept an empty path to replace the root. These operations keep sibling order and reject ambiguous duplicate keys.

## Typed values and output

`from_slice(input, len, &mut doc)` and its alias `from_str` decode any `ravel::Deserialize` type. The typed result owns its data. `from_value` and `to_value` convert between a document and a typed value. The [compiled examples](tests/general.rt) include nested tuples, optional fields and tagged results. The [enum fixtures](tests/buffers.rt) cover externally tagged tuple variants, malformed payloads and alternative input forms. For example, `{"Sample":[42,true]}` decodes to a named variant that serializes as `{"Sample":{"value":42,"ok":true}}`. These tests require the matching Ravel derive changes.
The [derived client example](tests/derive.rt) combines `#[derive(Serialize, Deserialize, Drop)]` with `ravel::record!` for field renaming, missing defaults and skipped local state.

The [slot example](tests/derive.rt) uses `#[ravel(with = slot)]` to
translate between zero-based indices and one-based wire values. The
[slot module](tests/derive/slot.rt) defines both conversions. Use
`serialize_with = slot::serialize` or `deserialize_with = slot::deserialize`
to change just one direction. Build with the matching Ravel revision.
Errors returned by the hooks are data errors. Discard partial output
if an encoder fails.

To borrow typed fields, use `from_slice_borrowed` or `from_str_borrowed`.
The parser decodes escapes into the document. Returned fields borrow
that document, so the original input may go out of scope. This matches
decoding from a borrowed serde_json Value, including escaped strings.
The document must stay alive and unchanged until the last use of the
result.

```rust
use ravel::{BorrowDeserialize, BorrowedStr, Document};
use ravel_json::{Error, from_slice_borrowed};

#[derive(BorrowDeserialize, Drop)]
struct User<T> { name: T, active: bool }

fn read<'a, const N: usize>(input: &[u8; N], doc: &'a mut Document<16, 256>)
    -> Result<User<BorrowedStr<'a, 256>>, Error> {
    from_slice_borrowed(input, N, doc)
}
```

Use Ravel's `borrowed_record!` for wire names, aliases, explicit defaults,
skips and `deny_unknown_fields`. A type error on an alias reports the
input key in its path. Serialization uses the canonical name. See the
[Profile tests](tests/borrowed.rt) for object and array inputs.

Use `from_value_borrowed` with an already parsed document. For a stream
use `StreamDeserializer::next_borrowed` or `Deserializer::deserialize_borrowed`.
Keep separate documents to retain multiple records. The byte view accepts
a decoded string and serializes as a numeric array. Use an owned byte
buffer for input arrays. See [borrowed records](tests/borrowed.rt).

A typed `char` accepts exactly one Unicode scalar, either literal or
escaped. A paired UTF-16 surrogate escape counts as one scalar. An
unpaired surrogate is a syntax error. Empty and multi-scalar strings
produce data errors. Writers use the short JSON escapes for backspace,
tab, newline, form feed and carriage return. Other control bytes below
32 use lowercase hexadecimal escapes. See the [character tests](tests/general.rt).

Call `to_writer(&value, output)` or `to_writer_pretty` on any `ravel::Serialize` type, including a borrowed subtree. The aliases `to_string` and `to_string_pretty` use the same borrowed UTF-8 output arrays. Read only the first `n` bytes on `Ok(n)`. Discard partial output on error. Pretty output uses two spaces per level. `Serializer::new` and `Serializer::pretty` support direct event writes. Call `finish()` after writing one balanced value. A serializer uses one frame slot per output byte of capacity.

## Owned numbers and buffered I/O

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

## Preserve raw JSON

`from_raw` validates a complete input with a scratch document and returns a `RawValue` borrowing the original bytes. `to_raw_value` borrows a newly serialized output buffer. Use `copy_to` or `Serializer::raw_value` to preserve internal whitespace and escape spelling while excluding surrounding whitespace. [The stream tests](tests/streams.rt) read a raw fragment, reuse the scratch document for typed values and embed the original fragment in an array.

## Compatibility helpers

- `quote(input, len, output)` validates UTF-8 and writes a complete JSON string, including quotes.
- `parse`, `write`, `decode` and `encode` retain the original `ravel::Object` and `Encode`/`Decode` API for [small records](tests/main.rt). Only these helpers limit objects to eight distinct fields, 128-byte keys or string values, signed 32-bit integers and integer lists with up to 64 nested bracket or integer tokens.

## Errors

`Error` carries a `Kind` and a zero-based byte `offset` into the input, pointer or output. A truncated token points to EOF. A typed conversion error after parsing points to the end of the input. `Kind::Schema` preserves Ravel’s typed cause. An output capacity error points to the first byte that did not fit. Use `classify()` for the category or `location(input, len)` for one-based lines and byte columns. For typed stream reads a schema error points to the next cursor position.

Use `error.line()`, `error.column()` and `error.message()` when the input
is no longer available. The document parser saves positions only on failure.
Line numbers start at one. Columns count bytes through the offending token.
EOF in empty input is line 1 column 0, and EOF after a newline is column 0
on the next line. For a typed mismatch the parser uses the failed child token to calculate
the saved position, while the raw offset retains the cursor position. The message has a fixed
64-byte buffer and a public `len`. It excludes the position and input
contents. Schema failures retain the detailed cause in `Kind::Schema`.

For schema failures, `error.path()` exposes the Ravel diagnostic path,
for example `rows[1].id`. Use `as_bytes()` up to `len()` and check
`is_truncated()` for the 128-byte limit. The path can contain untrusted
map keys. A missing key points to the containing object. The parser
rescans a validated input only on error to locate the child token.
A typed stream reports absolute positions even after earlier values.

The original `location(input, len)` still reports the one-based position of
the raw offset. For example, a malformed four-digit Unicode escape can
point to the first invalid digit there, while `column()` reports the
end of the four digits. Errors without source positions return zero for
both accessors. Construct these with `Error::new(offset, kind)`. When
matching `Error { offset, kind, .. }`, include the rest pattern because
the diagnostic fields are private.

Use `as_array()` to iterate elements and `as_object()` to iterate key/value
pairs in source order. `as_null()` checks for null. `is_f64()` recognizes
finite decimal and exponent forms. `StreamDeserializer::end()` checks that
only whitespace remains.

## Owned strings and tuple conversions

Use `ravel::String<8192>` for an owned value larger than the 128-byte
`Text` limit. The capacity counts UTF-8 bytes. Choose enough space in
the document and output buffer as well. `push_str(&bytes, len)` checks
the prefix before appending. Read only the first `len()` bytes from
`as_bytes()`. Clearing a string resets its length and keeps its storage.
Object names and numeric tokens retain their separate limits.

A pair of `serialize` and `deserialize` functions in a module can convert
newtype structs, tuple positions and named enum fields. The JSON tests use
a one-based index on the wire.

```rattle
// Index uses a scalar on the wire. Indices uses an array.
ravel::record! { struct Index(#[ravel(with = slot)] pub u8); }
ravel::record! {
    struct Indices(
        #[ravel(with = slot)] u8,
        #[ravel(serialize_with = slot::serialize)] u8,
        #[ravel(deserialize_with = slot::deserialize, default = 7)] u8,
    );
}
```

On named variant fields put rename and alias attributes before the
conversion attribute. A missing trailing value uses its default. An
invalid present value fails that variant, allowing an untagged enum to
try its next candidate.

## Build and test

Use the self-hosted compiler from [Rattle 3237c1496](https://github.com/anthropics/rattle/tree/3237c1496bb7566637d2bacf51c67d8c984d4e56). Keep the upstream checkout named `rattle` beside `ravel` and `ravel-json`. The manifest uses the upstream standard core. Run the following from this repository for a quick test on x86-64 Linux.

```bash
mapfile -t inputs < <(sed 's/ /=/; s/ /,/g' crates)
rattle build --unproved --library-crates core --crate-name app --output ./test-app "${inputs[@]}" && ./test-app
```

For the bootstrap build, use `crates-bootstrap` in place of `crates`.
Rokio integrations use the same source with Rokio's bootstrap core.
Keep the Ravel, Ravel JSON and Rokio revisions together. The bootstrap
cores supply the runtime checks for Rust dialect modules on Linux x86-64.
Import `ravel::SerializerExt` and `ravel::DeserializerExt` for generic
field, element and visitor helpers.

### Proof scope

The expanded API has passed behavioral tests only. See the
[current proof status](PARITY.md#standard-core-and-bootstrap-builds). The verification
inputs here apply to the standard core manifest. The bootstrap adapters
have no formal verification.

The fast test skips verification. A verified build must pass the contracts, theorem and typing steps for the libraries, then check the application's theorem and Linux verdict. Include [proofs/Lib.antt](proofs/Lib.antt) as `--antt Lib.antt=proofs/Lib.antt` in this library's theorem step. It selects the standard core tactic.

The crate root uses plain Rattle. Modules marked `#![dialect(Rust)]` use runtime bounds and arithmetic checks, and integer casts there can truncate. A completed proof would cover safety under the declared contracts. It would allow panics and would not establish complete format correctness. Run the test program as a separate behavior check.

A successful test exits with zero. This build skips proofs. Use trusted
local fixtures only.

`StreamDeserializer::byte_offset` points just past the last complete value before intervening whitespace. On incomplete input it points back to the start of that value. Rebuild the stream from that offset when more bytes arrive.

Call `doc.sort_all_objects()` on a complete document before writing it to sort keys throughout the tree. Repeated keys remain in their original relative order. Parsing and writing alone preserve insertion order.

Use `serialize_entry` or `serialize_key` followed by `serialize_value` inside a map. Boolean and finite numeric keys become strings. Null and compound keys are rejected. Direct scalar writes still require string keys.

`Deserializer::from_slice(input, len)` and `from_str` support sequential `deserialize(&mut doc)` calls and `end()`. Convert to a typed stream with `into_iter::<u8, 16, 64>(&mut doc)` for an 8-bit integer and a document with 16 nodes and 64 payload bytes. `next()` returns `core::option::Option<Result<T, Error>>`. A schema error stops this iterator and leaves its byte offset at the start of the rejected value. The existing `StreamDeserializer::next_as` supports recovery after a schema mismatch.

## Mutable maps

`ravel_json::Map<T, N>` uses insertion order like serde_json with
`preserve_order`. Keys are UTF-8 `ravel::Text` values up to 128 bytes.
Specify a copyable value type for typed decoding. For mixed values,
`Map::from_object(&root)` copies the keys and borrows the values from
a parsed document. The document must outlive the map.

```rattle
let mut doc = ravel_json::Document::<16, 64>::new();
let input = b"{\"a\":1,\"b\":2,\"a\":3}";
let mut map: ravel_json::Map<u32, 3> =
    match ravel_json::from_slice(input, 19, &mut doc) {
        Ok(m) => m, Err(_) => return 1,
    };
let a = match ravel::Text::from_bytes(b"a", 1) {
    Ok(k) => k, Err(_) => return 2,
};
match map.entry(a).or_insert(0) {
    Ok(v) => *v += 1, Err(_) => return 3,
}
```

The example leaves `a` at 4. Duplicate keys replace the value in its
original position, including when all N slots are occupied. The separate
`ravel::Map` type continues to reject duplicates. Use `shift_remove` to
preserve order, or `remove` and `swap_remove` to move the last entry into
the removed slot. `sort_keys` sorts only the current object. The iterators
returned by `keys`, `values` and `iter` work in both directions.

Lookups scan at most N slots. `append` uses a temporary copy of the
destination and leaves both inputs unchanged on capacity failure.
For compiled examples see [the map tests](tests/map.rt).

`Map::iter_mut()` yields immutable keys with mutable values.
`values_mut()` skips the keys. Finish using each borrowed item before
advancing its cursor. `into_values()` owns a snapshot of the copyable map
and returns values by value. All three support `next()`, `next_back()`
and `len()` on the remaining range, in insertion order.

With the `ravel::Serializer` trait in scope, use
`writer.collect_map(map.iter())` to write the remaining entries of a
cursor or `writer.collect_seq(map.values())` for an array. The latter
also accepts `keys()` and `into_values()`. Direct writes preserve repeated
keys from custom pair iterators. Inserting a repeated key into a typed
map first replaces its previous value. An unsupported key stops the
iterator at that entry and can leave partial output in the writer.

### Optional async I/O with Rokio

The [crates-rokio](crates-rokio) manifest adds the separate
`ravel_json_rokio` adapter to the existing codec. It requires sibling
Ravel and Rokio checkouts, including Rokio's `fs` module for the test.
Use `manifest=crates-rokio` in the build instructions. The test uses
exclusive creation in a writable current directory and removes its fixture.

```rattle
use ravel_json::{Document, Error};
use ravel_json_rokio::{from_reader, to_writer};

async fn transfer(input: &mut rokio::fs::File, output: &mut rokio::fs::File)
    -> Result<(), Error> {
    let mut bytes = [0u8; 128];
    let mut doc = Document::<16, 64>::new();
    let value: u32 = match from_reader(input, &mut bytes, &mut doc).await {
        Ok(n) => n, Err(e) => return Err(e),
    };
    to_writer(output, &value, &mut bytes).await
}
```

`from_reader` reads one document through EOF from an `AsyncRead`.
Use a bounded reader for a stream that stays open. A full input buffer
requires a one-byte probe to distinguish EOF from overflow. If the probe
reads a byte, the adapter consumes it and returns `Kind::Capacity`.
`to_writer` and `to_writer_pretty` serialize into the supplied buffer before
writing to an `AsyncWrite`. Encoding failures leave the writer untouched.
The adapter retries interruptions, handles short transfers and returns
`Kind::Io` with the signed error and byte offset. Flush buffered writers
separately. Cancellation can leave a partially transferred document.

The [record fixtures](tests/derive.rt) also exercise Ravel field aliases
and positional input. For a field marked
`#[ravel(rename = "newId", alias = "oldId")]`, either key is accepted
on input and only `newId` is emitted. Supplying both is an error.
Arrays use declaration order and omit skipped fields. An optional field
can be absent in an object. In an array, supply null in its position
unless the field has an explicit default.

The [Rokio tests](tests/rokio.rt) include a JSON request and response
over a one-byte `rokio::io::duplex` channel. The sender closes its write
direction after the request to signal EOF and then reads the response.
The tests also check that a disconnected reader produces
`Kind::Io(-32)` at byte zero. These examples require Rokio's in-memory
stream APIs.

The [enum visitor examples](tests/buffers.rt) decode JSON values through
Ravel's `EnumAccess` and `VariantAccess`. Invalid tags, duplicate tags,
wrong tuple lengths and non-null unit payloads are rejected. This path
uses an already parsed document and returns Ravel schema errors without
the original input positions.

### Flattening JSON fields

With a matching Ravel checkout, use `#[ravel(flatten)]` in
`ravel::record!` on a named record or a catch-all `ravel_json::Map<T, N>`.
The map receives remaining entries in input order. Explicit fields and
their aliases do not use map capacity. Repeated map keys keep the last
value in the original position. Named records should have disjoint keys,
with a single catch-all map last among the flattened fields. A flattened
record rejects positional arrays. See [the envelope example](tests/derive.rt).

The [Rokio adapter tests](tests/rokio.rt) exchange a typed request and a
numeric response over both a one-byte memory stream and a Linux Unix
socket pair. They require Rokio with `net::UnixStream`. The client closes
its write half to delimit the request and reads the response until EOF.

The [async tests](tests/rokio.rt) also feed newline-delimited JSON through
Rokio's `BufReader::lines` on a Unix socket pair. Each line is decoded
independently with `from_slice`. The test cancels a partial read, resumes
the first record, checks a malformed line and reads a final valid record
without a trailing newline.

Run the `crates-rokio` test binary with `--stdio` to process JSON Lines
from standard input. For example, `{"ok":true,"id":42}` produces
`{"id":42,"ok":true}` on stdout. Each valid item is flushed immediately.
Malformed JSON and type errors produce `invalid record` on stderr and
processing continues. This fixture accepts UTF-8 lines up to 256 bytes
with a 32-entry document. Stream errors, invalid UTF-8 and oversized
lines end the process with a nonzero exit code. It requires Rokio's
`io::stdin`, `io::stdout` and `io::stderr`.

The [record tests](tests/derive.rt) exercise Ravel's `skip_serializing`,
`skip_deserializing` and `skip_serializing_if` with renamed fields, aliases,
default values and positional arrays. Skipping an entry during output
omits its key entirely.

### Deferred and framed values

`RawValue::get()` returns the backing array, start offset and byte length.
Use only that range. `raw.into_deserializer()` decodes exactly that fragment
without copying it, even after the parent stream has advanced. Errors use
offsets in the original input. See [the stream tests](tests/streams.rt).

For a length-framed socket, use Rokio's `BufStream` with `take(length)`
before calling the async `from_reader`. The limit supplies EOF without
closing the socket. Reset it only after consuming the frame. The
[duplex test](tests/rokio.rt) recovers from a malformed middle frame,
retains prefetched input and flushes a response on the same stream.

The [derive tests](tests/derive.rt) exercise Ravel's
`#[ravel(untagged)]` enums, including overlapping integer variants,
object and tuple payloads, null, and unmatched values.

Use `#[ravel(other)]` on the final unit variant of an externally,
internally or adjacently tagged enum to accept unknown tag names.
Known variants and their aliases still validate their payloads. The
catch-all consumes a unit payload under the usual rules for that
representation. It serializes with its own name or rename and loses
the original tag.

A tagged enum may also end with individual `#[ravel(untagged)]` variants.
The decoder retries the entire JSON value when the tagged form fails,
including when a known tag has an incompatible payload. The first matching
fallback writes its payload without the tag. See `MixedAdjacent` in the
[derive tests](tests/derive.rt).

### JSON enum representations

The [derive tests](tests/derive.rt) also exercise Ravel's tagged enums.
With `#[ravel(tag = "type", content = "data")]`, an Open variant can
serialize as `{"type":"Open","data":{"id":9}}`. With just
`#[ravel(tag = "type")]` it becomes `{"type":"Open","id":9}`.
Both forms accept a tag after the payload and reject duplicate tags.
Internal tagging supports unit variants, named fields and newtypes
wrapping a record, map, unit or another internally tagged enum. Each
layer consumes its own tag. Use distinct key names at every layer.
Adjacent tagging also accepts scalar newtypes and tuples.

The [tuple field tests](tests/derive.rt) exercise Ravel’s defaults and
skip attributes. For example, a tuple variant with two trailing defaults
can decode `{"Tuple":[1]}` and write `{"Tuple":[1,0,123]}`. A present
`null` still fails for a required integer. Skipped positions emit no
placeholder. Untagged decoding can try another tuple when a field
has the wrong type.

Ravel records with `#[ravel(deny_unknown_fields)]` classify unexpected
object keys as data errors. A single-field `#[ravel(transparent)]`
wrapper encodes its inner value directly. The [codec tests](tests/derive.rt)
cover aliases, escaped keys, duplicate input and positional records.

`OwnedRawValue<M>::from_string(&bytes, len, &mut scratch)` validates
one JSON value and owns up to M bytes after removing surrounding
whitespace. Use `raw.to_owned::<M>()` to retain a validated stream
fragment past the input buffer's lifetime. Both preserve interior
spacing, escapes and number spelling. `get()` borrows the array and
length, `as_raw()` returns a view suitable for a writer or deserializer,
and `into_inner()` moves the array and length out.

Named structs can use Ravel's eight Serde field naming rules. The
[round-trip tests](tests/derive.rt) cover `rename_all` with aliases,
explicit renames, strict validation, defaults and conditional omission.

Floating-point output uses fixed notation for decimal orders -6 through
12 for `f32` and -5 through 15 for `f64`. Outside these intervals it uses
scientific notation. Parsing raw tokens into a document still preserves
the spelling supplied by the sender, including `-0` and wide integers.

[Enum naming tests](tests/derive.rt) compare all eight Serde naming
rules, including acronyms and digits, with external, internal and
adjacent tags. The tests also cover `rename_all_fields` on all four
representations, including untagged enums. Use a sibling Ravel checkout
with both enum rules. Fields renamed by the rule accept only their wire
spelling and any declared aliases. Missing optional fields still decode
to `None`. The override fixtures exercise variant renames, input aliases,
per-variant field casing and duplicate names, including untagged fallback.
They require the sibling Ravel checkout with enum override support.

Match `map.entry(key)` on `map::Entry::Occupied` or `Vacant` for direct
access. The entry holds an exclusive borrow of the map. Occupied entries
can read, replace or remove the value even at capacity. As in serde_json
with `preserve_order`, `remove` and `remove_entry` swap in the last member.
Use `shift_remove` or `shift_remove_entry` to keep the other keys in order.
Checked access and insertion return a Ravel `Result`. A vacant insertion
into a full map returns `Error::Capacity` without changing the map.

`ravel::ByteBuf<N>` reads a JSON string as decoded UTF-8 bytes or an
integer array as raw bytes. Both serialize as an array, matching
`serde_bytes::ByteBuf`. The [binary cases](tests/general.rt) include
escaped NUL, multibyte text, 255, invalid numbers and capacity errors.
The document parser still validates UTF-8 and surrogate pairs before
deserialization, including when the target is binary.

The Rokio adapter's `to_writer` and `to_writer_pretty` return once the
writer accepts the encoded bytes. Await `AsyncWriteExt::flush` separately
to check for errors from the final file transfer. For earlier failures,
the JSON I/O error offset counts bytes accepted by the writer. The
[adapter tests](tests/rokio.rt) exercise three-byte file transfers and a
deferred write error using Rokio's `File::set_max_buf_size`.

Custom `Serialize` implementations can call `serializer.collect_str(self)`
with Ravel's `ser::Display`. The same quoting rules apply in object keys
and values. The formatting limit is 4096 UTF-8 bytes before JSON escaping.
See `tests/general.rt` for a formatted key and nested tuple and struct
variants using `end_variant()`.

### Defaults on named enum fields

The [enum tests](tests/derive.rt) exercise missing fields, conflicting
aliases, ignored input, conditional output and untagged fallback.
In `ravel::record!`, put a field's `#[ravel(default = 5)]` after its
rename and alias attributes. For conditional output with a default,
write `#[ravel(skip_serializing_if = omit_zero, default = 0)]` where
`omit_zero` takes a reference to the field. A missing key uses the
default. A present value, including JSON null, must decode to the field
type. These options require the matching Ravel update.

### Directional enum variants

In `ravel::record!`, use
`#[ravel(rename(serialize = "current", deserialize = "legacy"))]`
to accept one name and emit another. Aliases apply only to input.
Whole variants support `skip`, `skip_serializing` and `skip_deserializing`.
Writing a rejected variant at the root returns a schema error at byte
zero and leaves the output untouched. Untagged decoding continues past
skipped alternatives. See [the wire mode tests](tests/derive.rt).
