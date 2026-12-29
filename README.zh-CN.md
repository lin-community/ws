# ws

[English](README.md) | 简体中文

纯 Lin、**零依赖**的 RFC 6455 WebSocket 帧编解码、握手校验、分片重组以及 `std.net` / `std.tls` / `std.http` 客户端与服务端库（面向 [Lin](https://github.com/linlang-dev/lin) 语言）。

## 特性

- **零依赖纯 Lin**：要求 **Lin `>=0.22.0`**，零外部依赖（`[pure]`）。`wss://` 直接委托官方 `std.tls`，PEM / X.509 根证书解析委托 `std.crypto`，SHA-1（`Sha1Bytes`、`Sha1Hex`）与 `Sec-WebSocket-Accept`（`ComputeAcceptKey`）为纯 Lin 实现。
- **RFC 6455 打开握手**：提供客户端密钥生成（确定性/自定义 RNG 辅助 `GenerateClientKey` 与操作系统 CSPRNG 的 `GenerateClientKeySecure`）、HTTP/1.1 升级请求构造（`BuildClientHandshake`）、服务端 `101 Switching Protocols` 响应校验（`ValidateServerHandshake`）以及 `std.http.Request` 服务端升级接口（`UpgradeRequest`、`UpgradeRequestWithProtocol`、`AcceptUpgrade`、`AcceptUpgradeWithOptions`、`AcceptUpgradeTls`、`AcceptUpgradeTlsWithOptions`、`AcceptHijacked`、`AcceptHijackedWithProtocol`、`AcceptStreamTls`）。
- **结构化错误（`WsError` / `WsErrorKind`）**：所有可失败公共 API 统一返回 `! WsError`（含 `kind: WsErrorKind`：`.InvalidInput` / `.Protocol` / `.LimitExceeded` / `.Timeout` / `.Closed` / `.Tls` / `.Io` 与 `message: String`，实现 `Eq` 与 `ToString`；相对 `0.4.x` 的 `! String` 为破坏性变更）。
- **SIMD 加速 Mask XOR**：`MaskSliceInto` / `MaskInto` / `MaskSlice` 与原地 `MaskInPlace` 使用 `core.simd.{U8x32, U8x16}`，经 `core.cpu.Has(...)` 动态门控（x86_64 AVX2 32B、ARM64 ASIMD/NEON 与 x86_64 SSE4.2 的 4×16B 展开），搭配 8B/4B 非对齐字 XOR 尾部、减法形式边界检查与安全标量回退（`MaskSliceIntoScalar`）。仅 `src/mask.lin` 内含窄作用域、严格边界检查的 `fixed` + `unsafe` 块用于 `U8x32`/`U8x16.{Load, Store}`（零 FFI、零 `unsafe` 公共 API）。
- **流式帧编解码与单拷贝帧头**：提供 `EncodeFrame`、零分配 `DecodeFrameHeader` / `DecodeFrameInto`（复用满容量 `dst` 时 `0 B/op`、`0 allocs/op`）、单拷贝帧头以及向后兼容的 `DecodeFrame` / `DecodeFrameAt`；支持 7-bit / 16-bit（`126`）/ 64-bit（`127`）载荷长度，严格执行 RFC 6455 协议校验（RSV1..3 位、最短长度编码、掩码方向、控制帧不变量与 `CloseCode` 合法性）。
- **分片状态机（`Assembler`）**：跨 `Continuation` 帧重组多帧 `Text` / `Binary` 消息，按 RFC 6455 §5.4 允许控制帧 `Ping` / `Pong` / `Close` 交错，并跨分片边界校验 RFC 3629 UTF-8。
- **统一 `Plain | Tls | Hijacked` 传输抽象（`Conn`）**：`Transport{ Plain(net.TcpStream) | Tls(tls.TlsStream) | Hijacked(http.Conn) }` 同时覆盖 `ws://`、`wss://` 与 `std.http.ResponseWriter.Hijack()` 升级（并在 `0.5.1` 新增 `WsCustomTransport`、升级额外请求头/Early-Data 与零分配中继缓冲）。读取直接追加到连接缓冲并做均摊 O(1) 压缩，写入直接流式发送 `Slice[U8]`。
- **安全 `wss://` 默认值**：`Connect` / `ConnectWithOptions` 优先完成 `std.tls` TLS 1.3 握手，默认校验系统根证书与主机名，证书或域名不匹配直接报错且绝不降级为明文；可通过 `ConnectOptions.rootCaPem` 指定自定义 CA PEM。
- **`std.http.Server` Hijack 支持**：`AcceptHijacked(conn, req, leftover)` 与 `AcceptHijackedWithProtocol(conn, req, leftover, subprotocol)` 接收自 `std.http.ResponseWriter.Hijack()` 移交的 `std.http.Conn`（明文 HTTP 或 HTTPS）。
- **零分配编码与广播原语**：`EncodeSliceInto`、`EncodeFrameInto` 与 `EncodeServerFrameInto` 直接将 RFC 6455 帧追加到调用方提供的 `List[U8]`；服务端可通过 `SendPreEncoded`、`SendPreEncodedBytes` 或 `SendPreEncodedBatch` 广播预编码无掩码帧。
- **全双工明文 TCP 拆分（`Conn.SplitPlain`）**：将明文 TCP `Conn` 拆分为共享原子 `core.atomic.Bool` `closed`/`closeSent` 标志与写锁的独立读端（`Conn`）与写端（`ConnWriter`），支持零竞争并发阻塞读写协程；TLS 与 hijack 连接返回 `.Err` 以保护单拥有者流状态。

## 安装

```toml
[dependencies]
"lin-community/ws" = "0.5.3"
```

```bash
lin fetch
```

`ws@0.5.3` 为 **0 依赖**包，最低要求 **Lin `>=0.22.0`**；新增 Autobahn RFC 6455 帧头预检防炸弹 DoS 加固（`Assembler.PreflightHeader`、`Conn.SetMaxFrameBytes` / `SetMaxMessageBytes` / `MaxMessageBytes`、`AcceptOptions.{maxFrameBytes, maxMessageBytes}`），修复超大控制帧按 RFC 6455 §5.5 返回 Close `1002`，并新增单端口升级接口 `AcceptUpgradeWithOptions` / `AcceptUpgradeTls`。

## 快速上手

### WebSocket 回显服务端（`std.net`）

```lin
import std.net
import ws

fun ServeEcho() -> Unit ! String {
	var addr = net.SocketAddr.New(net.IpAddr.LocalhostV4(), 9001 as U16)
	var listener = try net.TcpListener.Listen(addr)
	defer { listener.Close() }

	for {
		let tcpConn = try listener.Accept()
		_ = spawn {
			if let .Ok(client) = ws.AcceptStream(tcpConn) {
				var c = client
				defer { c.Shutdown() }
				for {
					match c.ReadEvent() {
						.Ok(.Text(msg)) => {
							_ = c.SendText("echo: " + msg)
						}
						.Ok(.Binary(bytes)) => {
							_ = c.SendBinary(bytes)
						}
						.Ok(.Close(_, _)) => break
						.Ok(_) => {}
						.Err(_) => break
					}
				}
			}
		}
	}
}
```

### 升级 `std.http.Server` 的 Hijack 连接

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

### WebSocket 客户端（`ws://` 与 `wss://`）

```lin
import ws

fun RunClient() -> Unit ! ws.WsError {
	var conn = try ws.Connect("ws://127.0.0.1:9001/chat")
	defer { conn.Shutdown() }

	try conn.SendText("Hello, WebSocket!")
	match try conn.ReadEvent() {
		.Text(reply) => Println(reply)
		_ => {}
	}
	try conn.Close(ws.CloseCode.NORMAL_CLOSURE, "done")
}
```

### TLS（`wss://`）客户端与服务端（`std.tls`）

```lin
import std.net
import std.tls
import ws

fun ConnectTrusted(pem: String) -> Unit ! ws.WsError {
	let opts = ws.ConnectOptions{
		serverName: "localhost"
		rootCaPem: pem
		readTimeoutMs: 5000
		headers: ["Authorization": "Bearer token"]
	}
	var conn = try ws.ConnectWithOptions("wss://127.0.0.1:9443/secure", opts)
	defer { conn.Shutdown() }
	try conn.SendText("secure hello")
	_ = try conn.ReadEvent()
}

fun AcceptTls(tcp: net.TcpStream, serverCfg: tls.TlsServerConfig) -> Unit ! ws.WsError {
	var conn = try ws.AcceptStreamTls(tcp, serverCfg)
	defer { conn.Shutdown() }
	_ = try conn.ReadEvent()
}
```

`ConnectOptions.enablePostQuantum` 仅为兼容 `0.3.x` 结构体字面量而保留（`std.tls` 使用 X25519 TLS 1.3，忽略此字段）。

## 说明

- 零 FFI、零 `unsafe` 公共 API；仅 `src/mask.lin` 使用窄作用域、严格边界检查的 `fixed` + `unsafe` 调用 `core.simd.{U8x32, U8x16}.{Load, Store}`。
- `DecodeFrameInto` / `DecodeFrameHeader` 直接解码进调用方复用的 `List[U8]`（预留容量时 `0 B/op`、`0 allocs/op`）；`DecodeFrameAt` / `DecodeFrame` 保留用于兼容并拷出拥有权的载荷。
- 同一 `Conn` 副本间的并发 `Send*` 由实例锁串行化；明文 TCP 可使用 `Conn.SplitPlain()` 获取零竞争 `ConnWriter` 供全双工协程使用；`ReadEvent` 需由单个读者协程驱动。
- `ConnectOptions.headers` 在建立连接前拒绝包含 CR/LF/NUL 的请求头名或值。
- 暂未实现 RSV1..3 / `permessage-deflate` 扩展（按 RFC 6455 拒绝）。

## 许可证

Apache-2.0
