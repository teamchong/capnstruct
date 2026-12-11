---
title: API Reference & Wire Format
description: Complete binary wire layout specification and TypeScript / WebAssembly API reference for capnstruct.
---

## Binary Wire Format Specification

Every `capnstruct` buffer is a standard C/Rust `#[repr(C)]` flat array followed by an optional variable-length tail arena:

```text
+-------------------------------------------------------------------+
| Fixed #[repr(C)] Struct Table (N * def.size bytes, 8B-aligned)    |
|   Row 0: [primitive fields ... | CapnStr   (u32 relOff, u32 len)] |
|   Row 1: [primitive fields ... | CapnSlice (u32 relOff, u32 len)] |
+-------------------------------------------------------------------+
| Tail Arena (UTF-8 strings & nested slice elements)                |
|   offset = structBaseOffset + relOff                              |
+-------------------------------------------------------------------+
```

### Alignment & Padding
Each field is aligned to `field.align` (`offset = (offset + align - 1) & ~(align - 1)`). The struct's total `size` (`stride`) is rounded up to `max(field.align)`.
### Relative Tail Descriptors (`str`, `slice(T)`, and `ref(T)`)
Stored inline as 8 bytes (`[u32 relOffset, u32 length]` for `str`/`slice`, or `[u32 relOffset, u32 present]` for `ref`, little-endian). When `len > 0` (or `present !== 0`), the payload lives at `structBaseOffset + relOffset`. When row 0 contains a variable-length field (`def._fv >= 0`), `pack()` places row 0's first variable data at the start of the tail arena (`tailStart`), allowing `StructDef.array(bytes)` to recover `rowCount = Math.floor(tailStart / def.size)` in `O(1)` without a separate framing header.

### Wire-Safe Pointer Bounds & Amplification Defense
`Uint8Array` sub-views are clamped to `[byteOffset .. byteOffset + byteLength]` so untrusted descriptors cannot bleed into surrounding `ArrayBuffer` memory. Every `[relOffset, length]` descriptor is checked against `[structEnd .. bufferEnd]` (`RangeError('Out of bounds')`), and `toObject()` / `toObjects()` enforce an `8x` traversal budget (min 64 KiB) against pointer-aliasing amplification attacks while preserving circular object graphs via `_rSeen`.

## Core API Reference

### 1. Schema & Field Descriptors

- `defineStruct(name?, fields | ((self) => fields))` / `struct(name?, fields | ((self) => fields))`: Compiles a `StructDef<F>` with a specialized monomorphic V8 `StructView` class. Pass a `(self) => ({ ... })` callback when defining self-referential fields (`ref(self)`, `slice(self)`) for 100% TypeScript type inference.
- `defineUnion(name, variants | ((self) => variants))` / `union(...)`: Tagged-union schema matching Rust `#[repr(u8)]` (unit-only, 1 byte, align 1) and `#[repr(C, u8)]` (1-byte discriminant + aligned payload union at `align_up(1, maxAlign)`). Supports `null` unit variants, primitives, structs, nested unions, `str`, `optStr`, `slice`, `ref`, and recursive `self` definitions. In JS, values read/write as `{ tag: 'Variant' }` (unit) or `{ tag: 'Variant', value }` (payload); invalid wire tags throw `RangeError`. Pure-JS UTF-8 fallback runs automatically in runtimes without global `TextDecoder`/`TextEncoder` (e.g. QuickJS).
- `u8`, `i8`, `u16`, `i16`, `u32`, `i32`, `f16`, `f32`, `u64`, `i64`, `f64`, `bool`: Little-endian primitive descriptors (`f16` uses 2-byte IEEE 754 half-precision float with `Float16Array` column support).
- `fixedStr(N)`: Inline fixed-length null-padded UTF-8 string `[u8; N]` (`align: 1, size: N`) with 0 tail indirection.
- `fixedBytes(N)`: Inline fixed-length byte array `[u8; N]` (`align: 1, size: N`) read as a zero-copy `Uint8Array`.
- `sentinel(prim, nullValue)` / `nullable(prim, nullValue)`: Maps an inline sentinel value (e.g. `-32768` for `i16` or `NaN` for `f32`) to `null` in JS with 0 extra wire bytes. Codegen emits `FIELD_NULL` constants and `field_opt(&self) -> Option<T>` helpers.
- `optStr` / `nullable('str')`: Zero-overhead optional UTF-8 string (`CapnOptStr`, 8 bytes `[u32 off, u32 len]` where `{0, 0} = null`, `{1, 0} = ""`, `{off, len} = non-empty`).
- `scaled(prim, factor, { null? })`: Fixed-point scaled primitive (stores `Math.round(val * factor)` in `prim`, reads `raw / factor` as `number`).
- `ref(target)` / `ref(self)` / `ref(() => target)`: 8-byte relative-offset nullable/circular struct reference (`[u32 relOffset, u32 present]`). Supports self-referential (`ref(self)`) and mutually recursive (`ref(() => OtherStruct)`) schemas, cycle-safe packing (`pack()`), `O(1)` zero-copy view traversal and pointer relinking (`row.next = otherRow`), and cycle-preserving `toObject()` / `toObjects()`.
- `slice(element)` / `slice(self)` / `slice(() => Element)` & `fixedArray(element, N)`: `slice` is an 8-byte relative-offset variable-length slice (`[u32 relOffset, u32 length]`); `fixedArray` is an inline `[T; N]` array. For unions, `slice(Union)` and `fixedArray(Union, N)` return a lazy zero-copy `UnionArrayView` (with `at(i)`, `tagAt(i)`, `set(i, val)` on mutable views, `subarray`/`slice`, `map`/`forEach`/`find`/`some`/`every`, `toObjects()`, and `[Symbol.iterator]`).
- `def.size` / `def.byteSize` / `def.stride` / `def.align` / `def.fields`: Fixed struct header byte size (including trailing alignment padding), byte alignment (`1`, `2`, `4`, or `8`), and map of field names to `{ name, desc, offset, size, align }`.
- **Phantom Type Helpers**: `typeof def.$view` (`InferView<typeof def>`), `typeof def.$mutView` (`InferMutView<typeof def>`), `typeof def.$draft` (`InferDraft<typeof def>`), `typeof def.$header` (`InferHeader<typeof def>`), `typeof def.$plain` (`InferPlain<typeof def>`), `typeof def.$input` (`InferInput<typeof def>`), plus `def.item(init)` identity helper for typing cyclic JS object literals (`nodeA.next = nodeB`) before `pack()`.

### 2. Packing, Read-Only Views & `produce()`

- `def.pack(rows)` / `pack(def, rows)`: Packs an array of plain JS objects, struct views, or positional tuples into a single 8-byte-aligned `Uint8Array`.
- `def.concatBytes(chunks)` / `concatBytes(def, chunks)`: Concatenates multiple `StructArrayView<F>` or `Uint8Array` chunks into a single packed `Uint8Array` via bulk `memcpy` when fixed-size.
- `def.view(source, optionsOrOffset?)` / `structView(def, source, ...)`: Wraps a single struct in `source` (`Uint8Array`, `ArrayBuffer`, `SharedArrayBuffer`, `DataView`, `WebAssembly.Memory`, or `WasmArena`) as a **read-only** `StructView<F>` without copying.
- `def.array(source, optionsOrOffset?, count?)`: Wraps a binary buffer as a **read-only** `StructArrayView<F>` with zero copying.
- `def.viewHeader(source, optionsOrOffset?)`: Wraps a partial binary buffer containing at least `def.byteSize` bytes (e.g. `await file.slice(0, def.byteSize).arrayBuffer()`) in a read-only type-safe `StructHeaderView<F>` exposing only inline fixed-offset fields (`toObject()` safely omits tail fields).
- `def.packEnvelope(row)` / `def.viewEnvelope(source)`: Wraps and unwraps a single root struct in a self-describing `CS01` schema-evolution envelope (header + FNV-1a type table + payload) for forward- and backward-compatible decoding across schema versions (`isUnknownVariant(v)` checks unknown union tags).
- `produce(base, recipe)` / `produce(recipe)`: Immer-style immutable updates over any `StructView<F>` or `StructArrayView<F>` (including `CS01` envelopes and schema-evolved views). Returns a new read-only view without mutating `base`; returns `base` directly in `O(1)` when `base.readonly` is true and no fields changed; uses an inline fixed-size fast path (`O(dirty fields)`) when only fixed-size fields change, and automatically repacks preserving cyclic/diamond `ref` graphs on variable-length or structural edits. Supports curried `const updater = produce((d: typeof MySchema.$draft) => { ... })`.
- `view.readonly`: `true` on read-only views (`view()`, `viewEnvelope()`, `array()`, `produce()`, `viewHeader()`, `from(buffer)`), `false` on explicit mutable views (`mutView()`, `mutArray()`, `create()`, `alloc()`, `shared()`, `inWasm()`, `from(rows)`). Attempting to mutate a read-only view throws a `TypeError` at runtime and is rejected by TypeScript at compile time.

### 3. Explicit Mutable Views (`mutView` / `mutArray` / `WasmArena`)

- `def.mutView(source, optionsOrOffset?)` / `mutStructView(def, source, ...)`: Wraps a single struct in `source` as a mutable `MutStructView<F>` for explicit in-place mutations.
- `def.mutArray(source, optionsOrOffset?, count?)`: Wraps a binary buffer as a mutable `MutStructArrayView<F>` (`set`, `push`, `pop`, `setColumn`, `compact`).
- `def.create(init?)`: Allocates a single mutable `MutStructView<F>` backed by a fresh buffer (`create(init).bytes` shares the exact same single-row binary format as `pack([init])`).
- `def.alloc(rowsOrCount)`: Allocates a mutable `MutStructArrayView<F>` backed by a fresh `ArrayBuffer` (`count` zero-initialized rows, or packs an array of objects).
- `def.shared(rowsOrCount)`: Allocates or packs a mutable `MutStructArrayView<F>` backed by a `SharedArrayBuffer` (with `ArrayBuffer` fallback) for zero-copy Worker `worker.postMessage(rows.buffer)` state sharing.
- `def.inWasm(wasmMemoryOrExports, rowsOrCount)`: Allocates or packs a mutable `MutStructArrayView<F>` directly inside WebAssembly memory (via `WasmArena`, `WebAssembly.Instance` / exports with `capn_alloc` or `alloc`, or raw `WebAssembly.Memory`) and returns `{ view, ptr, len, byteLength }` ready to pass straight into `wasm.exports.run_kernel(ptr, len)`.
- `def.from(rowsOrBuffer)`: Packs an array/iterable of plain JS objects into a mutable `MutStructArrayView<F>`, or wraps a binary buffer as a read-only `StructArrayView<F>`.
- `mutView.set(field, value)` / `mutView.set(partialObject)` / `mutView.set(tuple)`: Updates one or more fields in place on a `MutStructView<F>`.
- `mutRows.push(...items)` / `mutRows.pop()`: Appends rows in-place on a `MutStructArrayView<F>` (automatically growing capacity as needed), or removes and returns the last row as `PlainStructValues<F> | undefined`.
- `mutRows.setColumn(field, values)`: Bulk-writes a primitive column from any `ArrayLike` on a `MutStructArrayView<F>`.
- `mutView.compact()` / `mutRows.compact()`: Strips dead tail bytes and rebinds the mutable view in-place to a tight `Uint8Array`.

### 4. Cursors, Querying, Columns & Materialization

- `rows.length` / `rows.stride` / `rows.byteLength` / `rows.byteOffset` / `rows.buffer` / `view.bytes` / `rows.bytes`: View dimensions and underlying wire-ready `Uint8Array` (on read-only views, `.bytes` never mutates `this`; on dirty mutable views, `.bytes` compacts in place).
- `view.usedByteLength` / `view.deadByteLength` / `view.compactionRatio`: Active + dead bytes, reclaimable dead tail bytes, and ratio (`0..1`) of dead tail bytes to total used bytes.
- `rows.at(index, cursor?)` / `rows.cursor(index?)` / `view.seek(index)`: `rows.at(i)` returns a `StructView<F>` (using a 256-slot ring pool or provided `cursor`); `rows.cursor(i)` returns a reusable flyweight cursor repositioned in `O(1)` via `cursor.seek(i)` (`0` allocations; supports negative indices).
- `for (const row of rows)` / `rows.values({ flyweight?: boolean })`: Reuses a single flyweight cursor by default (`0` allocations). Pass `{ flyweight: false }` or use `rows.map(...)` / `rows.toObjects()` when collecting row instances into an array or `Set`.
- `rows.map(fn)` / `rows.forEach(fn)` / `rows.find(fn)` / `rows.some(fn)` / `rows.every(fn)`: Array-like iteration helpers (`rows.forEach` reuses a flyweight cursor with `0` allocations; `rows.map` passes a distinct view per row).
- `rows.subarray(begin?, end?)` / `rows.slice(begin?, end?)`: Zero-copy `StructArrayView<F>` (or `MutStructArrayView<F>`) slice over `[begin, end)` in `O(1)` without copying bytes.
- `rows.lowerBound(field, value)` / `rows.upperBound(field, value)` / `rows.rangeBy(field, min, max)`: `O(log N)` binary search and zero-copy range slicing over a sorted primitive column (`0` allocations).
- `rows.filter(predicate)` / `rows.filterBytes(predicate)`: Filters rows using a reusable flyweight cursor (`0` per-row JS objects) and returns a new `StructArrayView<F>` or tight `Uint8Array`.
- `rows.column(field)`: Extracts a `TypedArray` for a primitive field (zero-copy when `stride === field.size`).
- `view.toObject()` / `view.toJSON()` / `rows.toObjects()` / `view.toDebugObject()` / `rows.toDebugObject()`: Materializes plain JS objects (preserving cyclic `ref` graphs) or `{ schema, stride, rowCount, usedByteLength, deadByteLength, compactionRatio, data }` for structured debugging.

### 5. Rust / Go WASM Codegen & DevTools

- `toRustReprC(schemas, options?)` / `toGoStruct(schemas, options?)` (from `capnstruct/codegen`): Generates `rustc`-verified Rust `#[repr(C)]` structs, `#[repr(C, u8)]`/`#[repr(u8)]` enums, zero-unsafe `*Reader<'a>` / `CapnSliceReader` / `CapnError` / `CapnTable` decoders (`parse_envelope`, `reader`, `read_slice`), and `CapnBuilder` (`with_capacity`/`into_bytes`/`build_vec`/`build_envelope_vec`/`build_ref_opt`/`str_dedup`/`opt_str`/`opt_str_dedup`/`pack_slice`) with `{ builder: true }`, `{ unsafeSlice: false }` for `#![forbid(unsafe_code)]`, `{ wasmExports: false | 'cfg(...)' }`, and `{ allow: [...] }`, or `go build` / `tinygo build`-verified Go zero-copy structs and tagged unions (`CapnBytes`, `CapnView[T]`, `CapnSliceView[T]`, `CapnStr`, `CapnOptStr`, `CapnSlice[T]`, `CapnRef[T]`, `CapnBuilder`).
- `installDevtoolsFormatter()`: Auto-registered in browsers on `globalThis.devtoolsFormatters` (alongside `[Symbol.for('nodejs.util.inspect.custom')]()` in Node.js / Bun / Vitest) so `StructView` and `StructArrayView` format cleanly in `console.log()` and browser DevTools with zero eager row allocation.

