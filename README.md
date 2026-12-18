# Ravel JSON

Ravel JSON is a planned JSON encoder and decoder for [Rattle](https://github.com/anthropics/rattle). It will implement the data model defined by [Ravel](https://github.com/KiwiPopLLC/ravel).

**Status** — Design stage. No implementation has been released.

## First milestone

Parse a JSON object into a typed record and encode it back to JSON. Test escaped strings, Unicode, nested arrays, and truncated input. For malformed input, report the byte offset where parsing failed.
