# ws

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-dependency RFC 6455 WebSocket wire frame codec, opening handshake verifier, fragmentation assembler, and `std.net` / `std.tls` / `std.http` client & server for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **Zero dependencies, Pure Lin**: Requires **Lin `>=0.22.0`** with zero external packages (`[pure]`). TLS 1.3 `wss://` delegates directly to `std.tls`, certificate/PEM parsing delegates to `std.crypto`, and SHA-1 (`Sha1Bytes`, `Sha1Hex`) + `Sec-WebSocket-Accept` (`ComputeAcceptKey`) are implemented in pure Lin.
- **RFC 6455 Opening Handshake**: Client key generation (`GenerateClientKey` deterministic/custom-RNG helper and `GenerateClientKeySecure` OS CSPRNG key), HTTP/1.1 upgrade builder (`BuildClientHandshake`), server `101 Switching Protocols` response validator (`ValidateServerHandshake`), and `std.http.Request` server upgraders (`UpgradeRequest`, `UpgradeRequestWithProtocol`, `AcceptUpgrade`, `AcceptUpgradeWithOptions`, `AcceptUpgradeTls`, `AcceptUpgradeTlsWithOptions`, `AcceptHijacked`, `AcceptHijackedWithProtocol`, `AcceptStreamTls`).
- **Structured Error Handling (`WsError` / `WsErrorKind`)**: All fallible public APIs return typed `! WsError` with `kind: WsErrorKind` (`.InvalidInput`, `.Protocol`, `.LimitExceeded`, `.Timeout`, `.Closed`, `.Tls`, `.Io`) and `message: String`, implementing `Eq` and `ToString` (breaking change from `0.4.x` `! String`).
- **SIMD-Accelerated Mask XOR (`@NoGC`)**: `MaskSliceInto`, `MaskInto`, `MaskSlice`, and in-place `MaskInPlace` use `@NoGC` `core.simd.{U8x32, U8x16}` inner loops gated by `core.cpu.Has(...)` (4×32B AVX2 on x86_64, 8×16B unrolled ASIMD/NEON on ARM64 and SSE4.2 on x86_64) with 8B/4B unaligned SWAR word XOR tails (`84–91 GB/s` on Apple M6, `~600×` faster than scalar) and a safe scalar fallback (`MaskSliceIntoScalar`).
- **SIMD + SWAR RFC 3629 UTF-8 Fast Path**: `IsValidUtf8` / `IsValidUtf8Slice` use a `@NoGC` 4×16B (`64B`) `core.simd.U8x16` ASCII fast path + 8B SWAR tail (`~66 GB/s` on Apple M6, `>60×` faster than scalar), eliminating UTF-8 validation bottlenecks on large `Text` frames.
- **Streaming Wire Frame Codec & Zero-Copy Vectored I/O**: `EncodeFrame`, zero-alloc `WriteFrameInto` / `EncodeSliceInto` / `DecodeFrameHeader` / `DecodeFrameInto` / `Conn.ReadFrameInto` / `Conn.ReadMessageInto` / `Conn.SendTextSlice`, plus `TcpStream.WriteAllVectored` (`writev(2)`) header+payload coalescing for unmasked server frames and multi-frame `SendPreEncodedBatch` (zero payload copy on Plain TCP). Strict RFC 6455 protocol enforcement (RSV1..3 bits, minimal length encodings, masking direction, control-frame invariants, and wire `CloseCode` validation).
- **Fragmentation State Machine (`Assembler`)**: Reassembles multi-frame `Text` and `Binary` messages across `Continuation` frames while allowing interleaved `Ping` / `Pong` / `Close` control frames per RFC 6455 §5.4 and validating RFC 3629 UTF-8 across fragment boundaries.
- **Unified `Plain | Tls | Hijacked` Transport (`Conn`)**: `Transport{ Plain(net.TcpStream) | Tls(tls.TlsStream) | Hijacked(http.Conn) }` backs `ws://`, `wss://`, and `std.http.ResponseWriter.Hijack()` upgrades (plus `WsCustomTransport`, upgrade extra headers/Early-Data, and zero-alloc relay buffers added in `0.5.1`). Reads append directly into the connection buffer with safe amortized O(1) compaction, and writes stream `Slice[U8]` directly without intermediate copies.
- **Secure `wss://` defaults**: `Connect` / `ConnectWithOptions` perform `std.tls` TLS 1.3 handshake first, verify certificates and hostnames against system root CAs by default, and reject bad certificates or hostname mismatches without ever falling back to plaintext. Custom CA PEM bundles are supported via `ConnectOptions.rootCaPem`.
- **`std.http.Server` Hijack Support**: `AcceptHijacked(conn, req, leftover)` and `AcceptHijackedWithProtocol(conn, req, leftover, subprotocol)` accept a `std.http.Conn` transferred out of `std.http.ResponseWriter.Hijack()` (plain HTTP or HTTPS).
- **Zero-Alloc Encoding & Broadcast Primitives**: `EncodeSliceInto`, `EncodeFrameInto`, and `EncodeServerFrameInto` append RFC 6455 wire frames directly into a caller-provided `List[U8]`. Server connections can broadcast pre-encoded unmasked frames with `SendPreEncoded`, `SendPreEncodedBytes`, or `SendPreEncodedBatch`.
- **Full-Duplex Plain TCP Split (`Conn.SplitPlain`)**: Splits a Plain TCP `Conn` into an independent reader (`Conn`) and writer (`ConnWriter`) sharing atomic `core.atomic.Bool` `closed`/`closeSent` flags and the write serializer for zero-race concurrent blocking read/write coroutines. TLS and hijacked HTTP connections return `.Err` to protect single-owner stream state.

## Installation

```toml
[dependencies]
"lin-community/ws" = "0.5.4"
```

```bash
lin fetch
```

`ws@0.5.4` has **0 dependencies**, requires **Lin `>=0.22.0-rc.1`**, and optimizes the full wire data path with `@NoGC` 128B-unrolled SIMD masking (`84–91 GB/s`), `@NoGC` 64B SIMD UTF-8 validation (`66 GB/s`), `writev(2)` zero-copy `WriteAllVectored` header+payload coalescing & batching, `WriteFrameInto` / `SendTextSlice` / `ConnWriter.SendBinarySlice`, single-pass frame header decode in `ReadEvent`/`ReadMessageInto`, and sized `ReadMoreForNeed` reads.

## Benchmarks (Apple M6, `Lin 0.22.0-rc.1 --opt speed`)

| Workload | Before (`0.5.3`) | After (`0.5.4`) | Speedup / Reference |
|---|---:|---:|---|
| Mask 64 KiB (`MaskSliceInto`) | 36.13 GB/s (1,813 ns) | **84.68 GB/s (773 ns)** | **2.34×** vs 0.5.3 / **600×** vs scalar / **3.5×** vs Go (`24.16 GB/s`) |
| Mask 64 KiB (`MaskInPlace`) | 36.76 GB/s (1,782 ns) | **90.82 GB/s (721 ns)** | **2.47×** vs 0.5.3 |
| Mask 1 MiB (`MaskInPlace`) | 32.38 GB/s (32.4 µs) | **78.84 GB/s (13.3 µs)** | **2.43×** vs 0.5.3 / **2.08×** vs Go (`37.92 GB/s`) |
| UTF-8 Validate 64 KiB (ASCII) | 1.07 GB/s (61.0 µs) | **63.66 GB/s (1.03 µs)** | **59.3×** vs 0.5.3 |
| UTF-8 Validate 1 MiB (ASCII) | 1.07 GB/s (973.9 µs) | **66.81 GB/s (15.7 µs)** | **62.1×** vs 0.5.3 |
| Frame Encode/Decode 64 KiB (masked) | 516 / 515 kops/s | **1,151 / 1,181 kops/s** | **2.23× / 2.29×** (`75–77 GB/s`) |
| Loopback Echo 64 KiB Text (`ReadEvent`) | 5 kops/s (184.4 µs/rtt, 710 MB/s) | **18 kops/s (53.2 µs/rtt, 2,465 MB/s)** | **3.47×** bidir throughput |
| Loopback Echo 64 KiB Binary (zero-alloc) | 20 kops/s (49.5 µs/rtt, 2,646 MB/s) | **22 kops/s (44.9 µs/rtt, 2,916 MB/s)** | **+10.2%** (zero-copy `writev` + sized read) |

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
