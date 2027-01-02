# mmdb

English | [简体中文](README.zh-CN.md)

Pure-Lin MaxMind DB (`.mmdb`) v2 GeoIP reader with zero external dependencies. Requires Lin `>=0.22.0`.

## Installation

```toml
[dependencies]
"lin-community/mmdb" = "0.1.6"
```

```bash
lin fetch
```

## Features

- Supports 24-bit, 28-bit, and 32-bit search tree record sizes with hoisted `@NoGC` safe slice tree traversal, stack visited arrays, canonical IPv4 fast path, and zero-map-allocation streaming ISO country code extraction (`LookupIsoCode`).
- Supports IPv4 and IPv6 databases, including IPv4 lookups in IPv6 trees via `::ffff:0:0/96` with fallback to `::/96`.
- Full MMDB data section decoding: `Map`, `Array`, `Utf8`, `Bytes`, `U16`, `U32`, `U64`, `U128` (`hi`/`lo` `U64`), `I32`, `F64`, `F32`, `Bool`.
- Defensive decoding: pointer cycle detection, max nesting/pointer depth `32`, checked arithmetic, and strict bounds checks returning `.Err(MmdbError)` without panicking on truncated or malformed input.
- Optional filesystem loader `Reader.Open(path)` gated by `@When(BuildTarget.HAS_FS)`.
- Uses `core.alloc`-compatible pure Lin with no `std.ffi`, `@Extern`, or `@Link`.

## Quick Start

```lin
import mmdb

let reader = try mmdb.Reader.FromBytes(rawBytes)
let meta = reader.Metadata()

if let .Some(code) = try reader.LookupIsoCode("1.1.1.1") {
	// e.g. "US"
}

if let .Some(val) = try reader.LookupRaw(ipBytes) {
	if let .Some(country) = val.Get("country") {
		if let .Some(iso) = country.GetUtf8("iso_code") {
			// ...
		}
	}
}
```

## Public API

- `MmdbErrorKind`, `MmdbError`
- `MmdbMetadata`
- `MmdbValue` (`Map`, `Array`, `Utf8`, `Bytes`, `U16`, `U32`, `U64`, `U128(U64, U64)`, `I32`, `F64`, `F32`, `Bool`)
- `Reader`:
  - `FromBytes(data: Slice[U8]) -> Reader ! MmdbError`
  - `Open(path: String) -> Reader ! MmdbError` (`@When(BuildTarget.HAS_FS)`)
  - `Metadata(self) -> MmdbMetadata`
  - `LookupRaw(self, ipBytes: Slice[U8]) -> ?MmdbValue ! MmdbError`
  - `LookupIsoCode(self, ipStr: String) -> ?String ! MmdbError`

## Benchmarks

Measured on Apple Silicon (`aarch64-macos`) with `Lin 0.22.0` (`lin bench --opt speed --time 100ms --samples 3 .`):

| Benchmark | `0.1.3` | `0.1.6` | Speedup | Alloc / Heap (`0.1.6`) |
|---|---|---|---|---|
| `BenchLookupIsoCode32Bit` | `2.5 us` (`1.5 KB / 11a`) | `736.0 ns` | **3.40x** | `16 B / 1a` (`96x` less heap, `11x` fewer allocs) |
| `BenchLookupRaw24Bit` | `2.3 us` (`1.5 KB / 11a`) | `2.0 us` | **1.15x** | `1.5 KB / 11a` (`0 unsafe` tree traversal) |

## License

Apache-2.0
