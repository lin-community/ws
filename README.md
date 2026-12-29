# ws

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-dependency RFC 6455 WebSocket wire frame codec, opening handshake verifier, fragmentation assembler, and `std.net` / `std.tls` / `std.http` client & server for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **Zero dependencies, Pure Lin**: Requires **Lin `>=0.22.0`** with zero external packages (`[pure]`). TLS 1.3 `wss://` delegates directly to `std.tls`, certificate/PEM parsing delegates to `std.crypto`, and SHA-1 (`Sha1Bytes`, `Sha1Hex`) + `Sec-WebSocket-Accept` (`ComputeAcceptKey`) are implemented in pure Lin.
- **RFC 6455 Opening Handshake**: Client key generation (`GenerateClientKey` deterministic/custom-RNG helper and `GenerateClientKeySecure` OS CSPRNG key), HTTP/1.1 upgrade builder (`BuildClientHandshake`), server `101 Switching Protocols` response validator (`ValidateServerHandshake`), and `std.http.Request` server upgraders (`UpgradeRequest`, `UpgradeRequestWithProtocol`, `AcceptUpgrade`, `AcceptUpgradeWithOptions`, `AcceptUpgradeTls`, `AcceptUpgradeTlsWithOptions`, `AcceptHijacked`, `AcceptHijackedWithProtocol`, `AcceptStreamTls`).
- **Structured Error Handling (`WsError` / `WsErrorKind`)**: All fallible public APIs return typed `! WsError` with `kind: WsErrorKind` (`.InvalidInput`, `.Protocol`, `.LimitExceeded`, `.Timeout`, `.Closed`, `.Tls`, `.Io`) and `message: String`, implementing `Eq` and `ToString` (breaking change from `0.4.x` `! String`).
- **SIMD-Accelerated Mask XOR**: `MaskSliceInto`, `MaskInto`, `MaskSlice`, and in-place `MaskInPlace` use `core.simd.{U8x32, U8x16}` gated by `core.cpu.Has(...)` (AVX2 32B on x86_64, 4×16B unrolled ASIMD/NEON on ARM64 and SSE4.2 on x86_64) with 8B/4B unaligned word XOR tails, subtraction-form bounds checks, and a safe scalar fallback (`MaskSliceIntoScalar`). Only `src/mask.lin` uses a narrow, bounds-checked `fixed` + `unsafe` block exclusively for `U8x32`/`U8x16.{Load, Store}` (zero FFI, zero `unsafe` public API).
- **Streaming Wire Frame Codec**: `EncodeFrame`, zero-alloc `DecodeFrameHeader` / `DecodeFrameInto`, single-copy frame headers, and backward-compatible `DecodeFrame` / `DecodeFrameAt` supporting 7-bit, 16-bit (`126`), and 64-bit (`127`) payload lengths and strict RFC 6455 protocol enforcement (RSV1..3 bits, minimal length encodings, masking direction, control-frame invariants, and wire `CloseCode` validation).
- **Fragmentation State Machine (`Assembler`)**: Reassembles multi-frame `Text` and `Binary` messages across `Continuation` frames while allowing interleaved `Ping` / `Pong` / `Close` control frames per RFC 6455 §5.4 and validating RFC 3629 UTF-8 across fragment boundaries.
- **Unified `Plain | Tls | Hijacked` Transport (`Conn`)**: `Transport{ Plain(net.TcpStream) | Tls(tls.TlsStream) | Hijacked(http.Conn) }` backs `ws://`, `wss://`, and `std.http.ResponseWriter.Hijack()` upgrades (plus `WsCustomTransport`, upgrade extra headers/Early-Data, and zero-alloc relay buffers added in `0.5.1`). Reads append directly into the connection buffer with safe amortized O(1) compaction, and writes stream `Slice[U8]` directly without intermediate copies.
- **Secure `wss://` defaults**: `Connect` / `ConnectWithOptions` perform `std.tls` TLS 1.3 handshake first, verify certificates and hostnames against system root CAs by default, and reject bad certificates or hostname mismatches without ever falling back to plaintext. Custom CA PEM bundles are supported via `ConnectOptions.rootCaPem`.
- **`std.http.Server` Hijack Support**: `AcceptHijacked(conn, req, leftover)` and `AcceptHijackedWithProtocol(conn, req, leftover, subprotocol)` accept a `std.http.Conn` transferred out of `std.http.ResponseWriter.Hijack()` (plain HTTP or HTTPS).
- **Zero-Alloc Encoding & Broadcast Primitives**: `EncodeSliceInto`, `EncodeFrameInto`, and `EncodeServerFrameInto` append RFC 6455 wire frames directly into a caller-provided `List[U8]`. Server connections can broadcast pre-encoded unmasked frames with `SendPreEncoded`, `SendPreEncodedBytes`, or `SendPreEncodedBatch`.
- **Full-Duplex Plain TCP Split (`Conn.SplitPlain`)**: Splits a Plain TCP `Conn` into an independent reader (`Conn`) and writer (`ConnWriter`) sharing atomic `core.atomic.Bool` `closed`/`closeSent` flags and the write serializer for zero-race concurrent blocking read/write coroutines. TLS and hijacked HTTP connections return `.Err` to protect single-owner stream state.

## Installation

```toml
[dependencies]
"lin-community/ws" = "0.5.3"
```

```bash
lin fetch
```

`ws@0.5.3` has **0 dependencies**, requires **Lin `>=0.22.0`**, adds Autobahn RFC 6455 pre-allocation header pre-flight DoS hardening (`Assembler.PreflightHeader`, `Conn.SetMaxFrameBytes` / `SetMaxMessageBytes` / `MaxMessageBytes`, `AcceptOptions.{maxFrameBytes, maxMessageBytes}`), fixes RFC 6455 §5.5 Close `1002` on oversized control frames, and adds single-port `AcceptUpgradeWithOptions` / `AcceptUpgradeTls` helpers.

## Usage

### WebSocket Echo Server (`std.net`)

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

### Upgrading a Hijacked `std.http.Server` Connection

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

### WebSocket Client (`ws://` and `wss://`)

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

### TLS (`wss://`) Client & Server (`std.tls`)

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

`ConnectOptions.enablePostQuantum` is retained for `0.3.x` struct-literal compatibility and ignored by `std.tls` (which uses X25519 TLS 1.3).

## Notes

- Zero FFI and zero `unsafe` public API; only `src/mask.lin` contains a narrow, bounds-checked `fixed` + `unsafe` block for `core.simd.{U8x32, U8x16}.{Load, Store}`.
- `DecodeFrameInto` / `DecodeFrameHeader` decode directly into a caller-reused `List[U8]` (`0 B/op`, `0 allocs/op` when capacity is reserved); `DecodeFrameAt` / `DecodeFrame` remain available and copy/unmask payload bytes into an owning `List[U8]` for API compatibility.
- Concurrent writes (`Send*`) on copies of a `Conn` are serialized by an instance-level lock, and `Conn.SplitPlain()` provides a race-free `ConnWriter` for Plain TCP full-duplex coroutines; drive `ReadEvent` from a single reader coroutine.
- `ConnectOptions.headers` rejects header names/values containing CR, LF, or NUL before dialing.
- Extensions (RSV1..3 / permessage-deflate) are not implemented and rejected per RFC 6455.

## License

Apache-2.0
