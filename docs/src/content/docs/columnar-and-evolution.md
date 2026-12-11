---
title: Columnar Arrow/SIMD & Schema Evolution
description: Zero-copy TypedArray column projections for Apache Arrow, WebGPU, and SIMD, plus Cap'n-style wire stride schema evolution.
---

## 1. Columnar `TypedArray` Projections (`.column()` & `.setColumn()`)

In Apache Arrow, DuckDB-Wasm, Polars, WebGPU, and Chart.js, a non-null primitive column is simply a contiguous `Float64Array`, `Float32Array`, `Int32Array`, or `Uint32Array`.

Every `StructArrayView` provides `.column(fieldName)` and `.setColumn(fieldName, values)` with full static TypeScript return-type inference (`f64` &rarr; `Float64Array`, `u32` &rarr; `Uint32Array`, `i64` &rarr; `BigInt64Array`, etc.):

```ts
import { defineStruct, u32, f64, bool } from 'capnstruct';

// Case 1: Single-field struct (stride === field.size)
// -> Returns a zero-copy TypedArray sharing the same ArrayBuffer
const Sample64 = defineStruct('Sample64', { val: f64 });
const samples = Sample64.alloc(4);
samples.setColumn('val', [10.5, 20.5, 30.5, 40.5]);

const zeroCopyCol: Float64Array = samples.column('val');
console.log(zeroCopyCol.buffer === samples.buffer); // true (O(1) zero-copy)
// Case 2: Multi-field struct (stride > field.size)
// -> Extracts a contiguous TypedArray column across all rows in a tight C-stride loop
const Point = defineStruct('Point', {
  id: u32,
  active: bool,
  lat: f64,
  lon: f64,
});

const points = Point.alloc(3);
points.setColumn('id', [1, 2, 3]);
points.setColumn('lat', [37.7749, 35.6762, 51.5074]);
points.setColumn('lon', [-122.4194, 139.6503, -0.1278]);

// Hand directly to Apache Arrow (arrow.makeVector(lats)), WebGPU buffer, or SIMD:
const lats: Float64Array = points.column('lat');
console.log(Array.from(lats)); // [37.7749, 35.6762, 51.5074]
```

---

## 2. Cap'n-Style Schema Evolution (Forward & Backward Wire Stride Compatibility)

In distributed systems, edge Workers, and persistent storage, schemas evolve over time. Unlike rigid C structs (where adding a new field at the end of a struct breaks every existing binary payload), `capnstruct` supports **Cap'n-style wire stride compatibility** with zero per-row header overhead:

1. **Newer Schema Reading Older Binary Buffers**: Pass the older schema (or `{ stride: OldSchema.size }`) to `NewSchema.view(bytes, OldSchema)` or `NewSchema.array(bytes, OldSchema)`.
   - Fields present in the older wire stride are read directly from binary memory at zero cost.
   - Newly added trailing fields beyond `wireStride` return default values (`0`, `0n`, `false`, `""`, or empty `TypedArray` / `StructArrayView`) without reading out of bounds.
2. **Automatic Upgrade on Mutation**: If you assign to a newly added field on a view backed by an older, narrower wire stride, `capnstruct` upgrades the view/array to the full `NewSchema.size` stride in place.
3. **Older Schema Reading Newer Binary Buffers**: Pass `NewSchema` (or `{ stride: NewSchema.size }`) to `OldSchema.array(bytes, NewSchema)` so the older code steps through rows using the newer wire stride while reading the fields it knows about.

```ts
import { defineStruct, u32, f64, str, slice, pack } from 'capnstruct';

// Version 1 of the schema (16 bytes: x, y)
const PointV1 = defineStruct('PointV1', {
  x: f64,
  y: f64,
});

// Version 2 adds z, label, and flags at the end (40 bytes)
const PointV2 = defineStruct('PointV2', {
  x: f64,
  y: f64,
  z: f64,
  label: str,
  flags: slice(u32),
});

// Existing V1 wire payload from storage or an older client
const v1Bytes = pack(PointV1, [
  { x: 1.5, y: 2.5 },
  { x: 3.5, y: 4.5 },
]);

// Read V1 bytes using PointV2 schema (use mutArray for in-place upgrade, or produce() for immutable)
const v2View = PointV2.mutArray(v1Bytes, PointV1);

console.log(v2View.at(0).toObject());
// { x: 1.5, y: 2.5, z: 0, label: '', flags: [] }

// Mutating a newly added V2 field upgrades the mutable view to full V2 stride:
v2View.at(0).z = 99.5;
v2View.at(0).label = 'upgraded-in-place';
console.log(v2View.stride); // 40 (PointV2.size)
```

---

## 3. Self-Describing `CS01` Envelope Schema Evolution (JS & Rust)

For cross-process, persisted, or host/guest WASM payloads where reader and writer versions can drift independently, wrap the root struct in a self-describing `CS01` envelope:

- **Wire Header (16 + `typeCount * 8` bytes)**: `magic = "CS01"`, `version = 1`, `typeCount`, `rootHash` (32-bit FNV-1a hash of the root type name), `payloadOffset`, followed by an 8-byte wire descriptor `[typeHash: u32, wireSize: u16, payloadOffset: u8, variantCount: u8]` for every reachable struct and union type.
- **Backward Compatibility (v2 reader, v1 bytes)**: Appended struct fields beyond the sender's `wireSize` return typed defaults (`0`, `""`, `None`/`null`, empty slice, `Unknown(0)`).
- **Forward Compatibility (v1 reader, v2 bytes)**: Extra trailing fields are skipped via each type's recorded `wireSize`; union payloads are located via each union's recorded `payloadOffset` (even when a newer variant raises alignment from 4 to 8); newer union variant tags (`known_variants <= tag < wire_variant_count`) surface as `{ tag: '$unknown', rawTag }` in JS (check with `isUnknownVariant(v)`) and `MyUnionReader::Unknown(raw_tag)` in Rust.
- **Zero-Unsafe Rust Decoding**: `MyRoot::parse_envelope(&bytes)` validates the header and builds a `CapnTable`, and `MyRoot::reader(&bytes, &table)` returns a zero-copy `MyRootReader<'a>` that works on arbitrary unaligned `&[u8]` slices under `#![forbid(unsafe_code)]`.

```ts
import { isUnknownVariant } from 'capnstruct';

const envelope = PointV2.packEnvelope({ x: 1.5, y: 2.5, z: 3.5, label: 'v2', flags: [1, 2] });
const v1View = PointV1.viewEnvelope(envelope); // reads x=1.5, y=2.5 safely from v2 envelope
```

```rust
// Zero-unsafe Rust decoding of the exact same CS01 envelope (#![forbid(unsafe_code)])
let table = PointV1::parse_envelope(&envelope)?;
let v1 = PointV1::reader(&envelope, &table)?;
assert_eq!((v1.x()?, v1.y()?), (1.5, 2.5));
```
