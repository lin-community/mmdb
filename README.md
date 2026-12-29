# mmdb

English | [简体中文](README.zh-CN.md)

Pure-Lin MaxMind DB (`.mmdb`) v2 GeoIP reader with zero external dependencies. Requires Lin `>=0.22.0`.

## Installation

```toml
[dependencies]
"lin-community/mmdb" = "0.1.2"
```

```bash
lin fetch
```

## Features

- Supports 24-bit, 28-bit, and 32-bit search tree record sizes with hoisted record-size dispatch, fixed-pointer tree traversal, stack visited arrays, and unaligned big-endian reads.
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

## License

Apache-2.0
