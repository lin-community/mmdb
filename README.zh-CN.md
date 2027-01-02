# mmdb

[English](README.md) | 简体中文

纯 Lin 实现的 MaxMind DB（`.mmdb`）v2 GeoIP 解析器，零外部依赖。要求 Lin `>=0.22.0`。

## 安装

```toml
[dependencies]
"lin-community/mmdb" = "0.1.6"
```

```bash
lin fetch
```

## 特性

- 支持 24/28/32 位搜索树记录宽度，采用记录宽度分支外提的 `@NoGC` 安全切片树遍历、栈上访问记录数组、规范 IPv4 快速解析与零 Map 分配流式 ISO 国家码提取（`LookupIsoCode`）。
- 支持 IPv4 与 IPv6 数据库，包含通过 `::ffff:0:0/96`（并回退至 `::/96`）在 IPv6 树中查询 IPv4 地址。
- 完整支持 MMDB 数据区类型解码：`Map`、`Array`、`Utf8`、`Bytes`、`U16`、`U32`、`U64`、`U128`（`hi`/`lo` `U64`）、`I32`、`F64`、`F32`、`Bool`。
- 防御性解码：指针成环检测、最大嵌套/指针深度 `32`、受检算术与严格边界校验；遇到截断或畸形输入时返回 `.Err(MmdbError)` 而不 panic。
- 可选文件系统加载器 `Reader.Open(path)` 通过 `@When(BuildTarget.HAS_FS)` 条件编译。
- 兼容 `core.alloc` 的纯 Lin 实现，不含 `std.ffi`、`@Extern` 或 `@Link`。

## 快速上手

```lin
import mmdb

let reader = try mmdb.Reader.FromBytes(rawBytes)
let meta = reader.Metadata()

if let .Some(code) = try reader.LookupIsoCode("1.1.1.1") {
	// 例如 "US"
}

if let .Some(val) = try reader.LookupRaw(ipBytes) {
	if let .Some(country) = val.Get("country") {
		if let .Some(iso) = country.GetUtf8("iso_code") {
			// ...
		}
	}
}
```

## 公开 API

- `MmdbErrorKind`、`MmdbError`
- `MmdbMetadata`
- `MmdbValue`（`Map`、`Array`、`Utf8`、`Bytes`、`U16`、`U32`、`U64`、`U128(U64, U64)`、`I32`、`F64`、`F32`、`Bool`）
- `Reader`：
  - `FromBytes(data: Slice[U8]) -> Reader ! MmdbError`
  - `Open(path: String) -> Reader ! MmdbError`（`@When(BuildTarget.HAS_FS)`）
  - `Metadata(self) -> MmdbMetadata`
  - `LookupRaw(self, ipBytes: Slice[U8]) -> ?MmdbValue ! MmdbError`
  - `LookupIsoCode(self, ipStr: String) -> ?String ! MmdbError`

## 性能基准

在 Apple Silicon (`aarch64-macos`) 上使用 `Lin 0.22.0`（`lin bench --opt speed --time 100ms --samples 3 .`）实测结果：

| 基准项 | `0.1.3` | `0.1.6` | 加速比 | 内存 / 分配（`0.1.6`） |
|---|---|---|---|---|
| `BenchLookupIsoCode32Bit` | `2.5 us`（`1.5 KB / 11a`） | `736.0 ns` | **3.40x** | `16 B / 1a`（堆占用降低 `96x`，分配次数减少 `11x`） |
| `BenchLookupRaw24Bit` | `2.3 us`（`1.5 KB / 11a`） | `2.0 us` | **1.15x** | `1.5 KB / 11a`（搜索树遍历零 `unsafe`） |

## 许可证

Apache-2.0
