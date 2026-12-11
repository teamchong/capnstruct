---
title: vs. FlatBuffers, Cap'n Proto & Arrow
description: Measured head-to-head benchmarks, bundle sizes, call-site code, and architectural tradeoffs comparing capnstruct against Cap'n Proto (capnp-es), FlatBuffers, Apache Arrow, and JSON.
---

## "Didn't FlatBuffers, Cap'n Proto, and Arrow Already Solve This?"

If you already know binary serialization, this is the first question you should ask. **FlatBuffers**, **Cap'n Proto**, and **Apache Arrow** are mature, battle-tested formats, and `capnstruct` does not try to replace them for 10-language microservice RPC or warehouse analytics.

They leave a specific gap in **TypeScript / JavaScript, Web Workers, and Rust/Go WebAssembly**:

1. **Manual `TypedArray` / `DataView` layouts** give you exact C `#[repr(C)]` struct strides (castable directly to `&[T]` in Rust WASM, `unsafe.Slice` in Go, or `Float64Array` WebGPU/Arrow columns) and in-place writes, **at the cost of brittle byte-offset math and zero support for strings, variable-length arrays, tagged unions, or cyclic pointers**.
2. **IDL binary formats (`capnp-es`, `flatbuffers`, `apache-arrow`)** give you strings, nested lists, and unions, **at the cost of external C++ IDL compilers (`capnp`, `flatc`), vtable or 64-bit pointer headers that break `#[repr(C)]` compatibility, heavy or copy-prone JS runtimes, no in-place string mutation without leaking arena bytes or rebuilding the buffer, and strict tree-only pointers (no cycles)**.

`capnstruct` unifies both halves in a single zero-dependency package (`11.0 KiB` core / `16.0 KiB` full gzipped): plain TypeScript schema definitions with zero JS codegen, exact `#[repr(C)]` fixed struct tables paired with a relative-offset tail arena, read-only views by default with Immer-style `produce()` and explicit `mutView` / `mutArray` in-place mutation, cyclic `ref()` graphs, and `#![forbid(unsafe_code)]` Rust + Go/TinyGo codegen.

---

## 1. Head-to-Head Benchmarks (`N = 10,000` Mixed Records)

All five implementations encode, scan, walk, and update the **exact same `10,000`-record dataset** (`Endpoint`: `u32 id`, `u16 status`, `bool deprecated`, `f64 latencyMs`, 3 UTF-8 strings `method` / `path` / `summary`, variable-length `u32[] scores`, and a 3-variant discriminated union `Auth = None | Bearer(str) | RateLimit(u32)`), verified with identical output checksums across every library.

*Environment: Apple M4 Pro, Node.js `v24.15.0` (V8), `capnstruct@0.6.0`, `capnp-es@0.11.0` (`capnp 1.5.0`), `flatbuffers@25.12.19` (`flatc 25.12.19 --ts --gen-mutable`), `apache-arrow@21.1.0`. Median of 15 runs after warmup.*

### Throughput & Latency Across Workloads

| Workload (`10,000` `Endpoint` records) | `capnstruct` | Cap'n Proto (`capnp-es`) | FlatBuffers (`flatbuffers`) | Apache Arrow (`apache-arrow`) | `JSON` / `structuredClone` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Encode / Pack -> `Uint8Array`** | **10.5 ms** | 56.3 ms *(66.1 ms packed)* | **7.7 ms** | 10.1 ms | **4.3 ms** |
| **2. Full Walk (all scalars, 3 strings, `u32[]`, union)** | **1.99 ms** | 53.0 ms *(unframed)* / 53.3 ms *(framed)* | 3.30 ms *(1.7x slower)* | 6.36 ms *(3.2x slower)* | 4.27 ms *(2.1x slower)* |
| **3. Selective Filter (`2%` hits, lazy UTF-8 decode)** | **0.135 ms** | 2.89 ms *(unframed)* / 3.02 ms *(framed)* | 0.169 ms | **0.156 ms** *(columnar)* | 4.03 ms *(30x slower)* |
| **4a. In-Place Scalar + String Edit (1 row in `10k`)** | **0.0003 ms** *(+0 B growth)* | 0.0031 ms *(leaks +48 B/write)* | **N/A for strings** *(10.6 ms rebuild)* | **N/A** *(10.1 ms rebuild)* | 8.45 ms *(re-serialize)* |
| **4b. Immutable Copy-on-Write Scalar Edit (`Uint8Array` -> `Uint8Array`)** | **0.16 ms** *(`produce()` fast path)* | 0.44 ms *(`Message` copy + `toArrayBuffer`)* | 10.6 ms *(full rebuild)* | 10.1 ms *(full rebuild)* | 8.45 ms |
| **5. `10k` Doubly-Linked Cyclic Ring (`prev <-> next`)** | **3.86 ms pack / 3.79 ms 0-heap walk** *(0.031 ms in Rust WASM)* | **Unsupported** *(clones finite tree)* | **Unsupported** *(manual index tables)* | **Unsupported** *(tabular only)* | `JSON` throws `TypeError`; `structuredClone` 3.66 ms *(+1.76 MB heap)* |

### Wire Size & JS Bundle Size (`esbuild --minify` + `gzip -9`, Including `Endpoint` Schema)

| Library | Wire Payload (`10k` rows) | JS Bundle (Minified) | JS Bundle (`gzip -9`) | Build / Codegen Toolchain Required |
| :--- | :--- | :--- | :--- | :--- |
| **`capnstruct` (Core + schema)** | **1,924.9 KiB** | 30.4 KiB | **11.0 KiB** | **None** (pure TypeScript, 0 generated JS/TS files) |
| **`capnstruct` (Full + `produce()` + `WasmArena`)** | **1,924.9 KiB** | 46.1 KiB | **16.0 KiB** | **None** (`capnstruct/codegen` CLI only if generating Rust/Go) |
| **FlatBuffers (`flatbuffers` + `flatc --ts`)** | 2,047.9 KiB *(+123 KiB vtables)* | 14.3 KiB | **3.6 KiB** | C++ `flatc` binary + 5 generated `.ts` files for this schema |
| **Cap'n Proto (`capnp-es` + `capnpc-js`)** | 2,060.8 KiB *(1,648.4 KiB packed)* | 85.5 KiB | **22.8 KiB** | C++ `capnp` compiler + `capnpc-js` generated class bundle |
| **Apache Arrow (`apache-arrow` IPC)** | 1,835.3 KiB | 217.6 KiB | **50.4 KiB** | None in JS, but 50+ KiB gzipped runtime |
| **JSON (`UTF-8`)** | 2,635.7 KiB | 0 KiB | **0 KiB** | Built-in |

### Why Is `capnstruct` 26x Faster Than `capnp-es` and 1.7x Faster Than `flatbuffers` on Full Walk?

* **Flat `#[repr(C)]` stride + aligned `Uint32Array` loads vs. pointer/vtable indirection:** Reading `cur.status` or `cur.id` in `capnstruct` is a direct monomorphic offset read (`u32[(pos) >>> 2]` or `DataView.getFloat64`) while `cur.seek(i)` advances a single integer offset (`_o += stride`) with **0 wrapper allocations across all 10,000 rows**.
  * `capnp-es` allocates a wrapper `Struct` on `items.get(i)` and decodes 64-bit segment pointers (`2x u32` bitfield unpack + bounds/segment lookup) on every nested field and string.
  * `flatbuffers` performs two dependent loads per field (`bb_pos -> negative vtable offset -> i16 field slot -> value`).
* **Hybrid SWAR ASCII + Node `Buffer.utf8Slice` string decoding:** Short ASCII keys (`method = "GET"`, union tags, identifiers) decode inline in JS without crossing V8's C++ `SubArray` + `TextDecoder` boundary, while longer strings take a zero-allocation `Buffer.utf8Slice` path on Node/Bun.

---

## 2. Call-Site Ergonomics Side-by-Side

### Schema Definition

* **`capnstruct` (pure TypeScript, 0 build steps):**
  ```ts
  import { defineStruct, defineUnion, u32, u16, bool, f64, str, slice } from 'capnstruct';

  const Auth = defineUnion('Auth', { None: null, Bearer: str, RateLimit: u32 });
  const Endpoint = defineStruct('Endpoint', {
    id: u32, status: u16, deprecated: bool, latencyMs: f64,
    method: str, path: str, summary: str, scores: slice(u32), auth: Auth,
  });
  ```
* **Cap'n Proto** requires maintaining `.capnp` files with manual `@0..@8` field ordinals and running `capnp compile -o ./node_modules/.bin/capnpc-js`.
* **FlatBuffers** requires maintaining `.fbs` files and running `flatc --ts --gen-mutable`, emitting 5 separate generated files (`endpoint.ts`, `endpoint-batch.ts`, `auth-payload.ts`, `bearer.ts`, `rate-limit.ts`).

### Packing (Encoding)

FlatBuffers' pre-order builder **forbids creating strings or vectors while a table is open**, forcing callers to pre-allocate every nested offset bottom-up before starting the parent struct. Cap'n Proto requires imperative list/union cursor initialization (`_initItems`, `_initScores`). `capnstruct` packs plain TypeScript objects or positional tuples directly:

```ts
// capnstruct: plain typed objects (or positional tuples) -> 8-byte-aligned Uint8Array
const bytes = Endpoint.pack([
  {
    id: 1, status: 200, deprecated: false, latencyMs: 12.5,
    method: 'GET', path: '/v1/users', summary: 'List users',
    scores: [10, 20, 30], auth: { tag: 'Bearer', value: 'tok_live_123' },
  },
]);

// FlatBuffers: mandatory bottom-up offset juggling before startEndpoint()
const b = new flatbuffers.Builder(1024);
const mOff = b.createString('GET');
const pOff = b.createString('/v1/users');
const sOff = b.createString('List users');
const scOff = FbEndpoint.createScoresVector(b, [10, 20, 30]);
const authOff = FbBearer.createBearer(b, b.createString('tok_live_123'));
const epOff = FbEndpoint.createEndpoint(
  b, 1, 200, false, 12.5, mOff, pOff, sOff, scOff, FbAuthPayload.Bearer, authOff,
);
const itemsOff = FbBatch.createItemsVector(b, [epOff]);
b.finish(FbBatch.createEndpointBatch(b, itemsOff));
const fbBytes = b.asUint8Array();
```

*(On the Rust side, `capnstruct/codegen`'s `CapnBuilder` also includes a built-in `O(1)` `str_dedup` hash table that deduplicates repeated strings like HTTP methods, tags, and type names automatically -- something Cap'n Proto's tree-pointer rules forbid because two pointers cannot alias the same string in a Cap'n Proto message.)*

### Reading & Discriminated Unions

```ts
// capnstruct: read-only by default, 0-alloc cursor, native TypeScript union narrowing
const rows = Endpoint.array(bytes);
const cur = rows.cursor();
for (let i = 0; i < rows.length; i++) {
  cur.seek(i);
  if (cur.auth.tag === 'Bearer') {
    console.log(cur.method, cur.path, cur.auth.value); // TypeScript narrows cur.auth.value to string
  }
}

// FlatBuffers: method calls + manual union table cursor + enum switch
const batch = FbBatch.getRootAsEndpointBatch(new flatbuffers.ByteBuffer(fbBytes));
const ep = new FbEndpoint();
const bearer = new FbBearer();
for (let i = 0; i < batch.itemsLength(); i++) {
  batch.items(i, ep);
  if (ep.authType() === FbAuthPayload.Bearer) {
    ep.auth(bearer);
    console.log(ep.method(), ep.path(), bearer.token());
  }
}
```

---

## 3. Four Architectural Limits `capnstruct` Solves by Design

### 1. True C `#[repr(C)]` Shared Memory & Zero-Copy Columnar Slices

Cap'n Proto splits every struct into `[data section][64-bit pointer section]` with segment framing headers; FlatBuffers precedes structs/tables with negative vtable offsets. **Neither wire layout matches a native C/Rust `#[repr(C)]` struct array in `WebAssembly.Memory`.**

In `capnstruct`, fixed-size fields use exact C `#[repr(C)]` alignment and stride starting at byte `0` (verified by `const _: () = assert!(offset_of!(...) == ...);` in `toRustReprC`):
* Pure fixed-size schemas (`SpdSample`, `Vec3`, telemetry points) cast directly to `&[SpdSample]` in Rust (`unsafe.Slice` in Go) with **0 parsing, 0 FFI copies, and `WasmArena` auto-rebinding** across `memory.grow()`.
* Single-field schemas (`stride === field.size`) project a zero-copy `Float64Array` / `Uint32Array` via `rows.column('val')` straight into WebGPU or Apache Arrow.

### 2. Real Variable-Length Mutation + Safe Read-Only Defaults (`produce()`)

Both FlatBuffers and `capnp-es` have subtle traps when mutating existing buffers in JavaScript:

* **FlatBuffers `--gen-mutable` trap:** FlatBuffers cannot mutate strings, vectors, or unions at all (`ep.mutate_path === undefined`). Worse, because FlatBuffers omits default values (`0`, `false`) from the vtable unless `builder.forceDefaults(true)` was explicitly enabled when building, calling `ep.mutate_latency_ms(42.5)` on a row whose initial `latencyMs` happened to be `0` **silently returns `false` and drops the write**.
* **`capnp-es` buffer copy & arena leak:** Passing a `Uint8Array` or `DataView` to `new capnp.Message(u8, false)` **copies the entire buffer upfront** (`buf.buffer.slice(...)`). And when mutating strings on a live `Message`, `ep.path = '/short'` never reuses the existing text slot -- even overwriting a string with an equal- or shorter-length string allocates new words at the end of the segment (`+48 B` leaked per write in the benchmark above), with no `.deadByteLength` tracking or `.compact()` method.
* **`capnstruct` v0.6.0 model:**
  * `Schema.view()` and `Schema.array()` return **compile-time and runtime read-only views** (`view.readonly === true`), preventing accidental mutation of shared buffers.
  * **`produce(view, draft => ...)`** gives Immer-style immutable updates: `O(1)` identity return on no-ops, `O(dirty fields)` byte-patching when only fixed-size fields change (`0.16 ms` on a 2 MiB buffer), and automatic compact repacking when variable-length fields or array lengths change.
  * **`Schema.mutView()` / `Schema.mutArray()`** give explicit zero-copy in-place mutation: shorter or equal-length strings/slices overwrite in-place with **0 bytes of arena growth**, tail-tip extensions grow in-place with **0 dead bytes**, and `.compactionRatio` / `.compact()` strip dead bytes in a single pass before sending over the wire.

### 3. Cyclic & Shared Object Graphs (`ref((self) => self)`)

Cap'n Proto's security model requires pointers to form a **strict tree** (no shared or cyclic pointers). In `capnp-es`, assigning `node1.next = node0` invokes `copyFrom`, which **silently deep-clones a finite copy** rather than creating a cycle (and doubles wire size on repeated assignments). FlatBuffers and Apache Arrow likewise cannot represent cyclic pointers without manual integer ID lookup tables.

`capnstruct` encodes relative byte offsets (`[u32 relOffset, u32 present]`), tracks object identity during `pack()` to serialize arbitrary cyclic and diamond graphs in `O(N)`, traverses `node.next.next` in `O(1)` with zero heap allocations, and reconstructs exact cyclic JS references in `.toObject()` while enforcing an `8x` amplification budget against malicious buffers.

### 4. `#![no_std]` + `#![forbid(unsafe_code)]` Rust & QuickJS / Edge WASM Compatibility

* `capnstruct/codegen` generates self-contained Rust readers, `CS01` schema-evolution envelope parsers, and `CapnBuilder` writers that compile under `#![no_std]` and `#![forbid(unsafe_code)]` with **zero Cargo dependencies**.
* On the JS side, `capnstruct` includes a pure-JS UTF-8 fallback when `TextDecoder` / `TextEncoder` are absent, so it runs unmodified inside bare QuickJS WebAssembly plugins (`jco` / WASI components) where `capnp-es` and `flatbuffers` fail without polyfills.

---

## 4. Honest Decision Matrix: Which One Should You Pick?

| Scenario | Best Choice | Why |
| :--- | :--- | :--- |
| **Cross-company public RPC across C++, Java, C#, Python, Swift, Kotlin, Go, and Rust** | **Cap'n Proto / FlatBuffers / Protobuf** | Polyglot codegen across 10+ languages and long-lived external ecosystem tooling (`capnp` promise-pipelining, gRPC, `flatc`). |
| **Smallest possible read-only JS decoder (`< 4 KiB`) reading buffers built by C++ / Java** | **FlatBuffers** | Generated FlatBuffers reader classes + runtime weigh `~3.6 KiB` gzipped when a C++/Java backend already emits FlatBuffers and JS never mutates strings/arrays. |
| **Pure read-only columnar analytics (DuckDB-Wasm, Polars, PyArrow, DataFusion)** | **Apache Arrow** | Arrow's columnar validity bitmaps and dictionary batches hand directly into DuckDB/Polars with zero conversion, and match `capnstruct` (`0.156 ms` vs `0.135 ms`) on pure numeric filter scans. |
| **Small (`< 5 KB`), one-off HTTP payloads or local 3-field UI state** | **Plain JS Objects / JSON** | Native `JSON.stringify` / `JSON.parse` takes `< 0.05 ms` on tiny payloads with `0 KiB` bundle cost. |
| **TypeScript/JS <-> Web Workers (`SharedArrayBuffer`), WebGPU, Rust WASM, or Go/TinyGo WASM** | **`capnstruct`** | `0`-codegen TS schemas, `1.7x-26x` faster full walk in JS, exact C `#[repr(C)]` shared memory, `produce()` + leak-free in-place `mutArray` updates, cyclic `ref()` graphs, and `#![forbid(unsafe_code)]` Rust/Go WASM codegen in `11-16 KiB` gzipped. |
