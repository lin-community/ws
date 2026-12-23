# ws

纯 Lin、**零依赖**的 RFC 6455 WebSocket 帧编解码、握手校验、分片重组以及 `std.net` / `std.tls` / `std.http` 客户端与服务端库（面向 [Lin](https://github.com/linlang-dev/lin) 语言）。

## 特性

- **零依赖纯 Lin**：要求 **Lin `>=0.21.0`**，零外部依赖（`[pure]`）。`wss://` 直接委托官方 `std.tls`，PEM / X.509 根证书解析委托 `std.crypto`，SHA-1 与 `Sec-WebSocket-Accept` 为纯 Lin 实现。
- **RFC 6455 握手与 HTTP Hijack**：支持 `GenerateClientKey`、`GenerateClientKeySecure`、`BuildClientHandshake`、`ValidateServerHandshake`、`UpgradeRequest`、`UpgradeRequestWithProtocol`、`AcceptUpgrade`、`AcceptHijacked`、`AcceptHijackedWithProtocol`、`AcceptStreamTls`。
- **SIMD 加速 Mask XOR**：`MaskSliceInto` / `MaskInto` / `MaskSlice` 使用 `core.simd.{U8x32, U8x16}`，经 `core.cpu.Has(...)` 动态门控（x86_64 AVX2 / SSE4.2、ARM64 ASIMD），并提供安全标量回退实现 `MaskSliceIntoScalar`。仅 `src/mask.lin` 内含窄作用域、严格边界检查的 `fixed` + `unsafe` 块用于 `U8x32`/`U8x16.{Load, Store}`（零 FFI、零 `unsafe` 公共 API）。
- **流式帧编解码与分片重组**：支持 7-bit / 16-bit / 64-bit 载荷长度、严格 RFC 6455 协议校验、以及支持控制帧交错的 `Assembler` 分片状态机与 RFC 3629 UTF-8 校验。
- **统一传输抽象**：`Transport{ Plain(net.TcpStream) | Tls(tls.TlsStream) | Hijacked(http.Conn) }` 同时覆盖 `ws://`、`wss://` 与 `std.http.ResponseWriter.Hijack()`。
- **安全 `wss://` 默认值**：默认校验系统根证书与主机名，失败直接报错且绝不降级为明文；可通过 `ConnectOptions.rootCaPem` 指定自定义 CA PEM。

## 安装

```toml
[dependencies]
"lin-community/ws" = "0.4.0"
```

```bash
lin fetch
```

`ws@0.4.0` 为 **0 依赖**包，最低要求 **Lin `>=0.21.0`**。

## 快速上手

### 配合 `std.http.Server` 的 `Hijack()` 升级

```lin
import std.http
import ws

fun HandleWs(req: http.Request, rw: ^http.ResponseWriter) {
	let hijacked = match (*rw).Hijack() {
		.Ok(h) => h
		.Err(_) => return
	}
	var conn = match ws.AcceptHijacked(hijacked.0, req, hijacked.1) {
		.Ok(c) => c
		.Err(_) => return
	}
	defer { conn.Shutdown() }
	if let .Ok(.Text(msg)) = conn.ReadEvent() {
		_ = conn.SendText("echo: " + msg)
	}
}
```

### `wss://` 客户端与服务端（`std.tls`）

```lin
import std.net
import std.tls
import ws

fun ConnectTrusted(pem: String) -> Unit ! String {
	let opts = ws.ConnectOptions{
		serverName: "localhost"
		rootCaPem: pem
		readTimeoutMs: 5000
	}
	var conn = try ws.ConnectWithOptions("wss://127.0.0.1:9443/secure", opts)
	defer { conn.Shutdown() }
	try conn.SendText("secure hello")
	_ = try conn.ReadEvent()
}

fun AcceptTls(tcp: net.TcpStream, serverCfg: tls.TlsServerConfig) -> Unit ! String {
	var conn = try ws.AcceptStreamTls(tcp, serverCfg)
	defer { conn.Shutdown() }
	_ = try conn.ReadEvent()
}
```

`ConnectOptions.enablePostQuantum` 仅为兼容 `0.3.x` 字面量而保留（`std.tls` 使用 X25519 TLS 1.3，忽略此字段）。

## 说明

- 零 FFI、零 `unsafe` 公共 API；仅 `src/mask.lin` 使用窄作用域 `fixed` + `unsafe` 调用 `core.simd.{U8x32, U8x16}.{Load, Store}`。
- 同一 `Conn` 副本间的并发 `Send*` 由实例锁串行化；`ReadEvent` 需由单个读者协程驱动。
- 暂未实现 RSV1..3 / `permessage-deflate` 扩展（按 RFC 6455 拒绝）。

## 许可证

Apache-2.0
