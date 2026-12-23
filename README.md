# ws

Pure-Lin RFC 6455 WebSocket wire frame codec, opening handshake verifier, fragmentation assembler, and `std.net` client/server for the [Lin](https://github.com/linlang-dev/lin) programming language, with `wss://` TLS 1.3 support.

## Features

- **Pure Lin, clean boundary**: 100% pure Lin implementation including FIPS 180-4 SHA-1 (`Sha1Bytes`, `Sha1Hex`), RFC 6455 §4.2.2 `Sec-WebSocket-Accept` derivation (`ComputeAcceptKey`), and TLS 1.3 `wss://` through the `lin-community/tls` pure-Lin dependency.
- **RFC 6455 Opening Handshake**: Client key generation (`GenerateClientKey` deterministic/custom-RNG helper and `GenerateClientKeySecure` OS CSPRNG key), HTTP/1.1 upgrade builder (`BuildClientHandshake`), server `101 Switching Protocols` response validator (`ValidateServerHandshake`), and `std.http.Request` server upgraders (`UpgradeRequest`, `UpgradeRequestWithProtocol`, `AcceptUpgrade`, `AcceptStreamTls`).
- **Streaming Wire Frame Codec**: `EncodeFrame` and incremental partial-buffer `DecodeFrame` supporting 7-bit, 16-bit (`126`), and 64-bit (`127`) payload lengths, symmetric 32-bit XOR client masking with a `@NoGC` 64-bit word-unrolled XOR kernel (`32B`/`8B` loops + scalar tail), and strict RFC 6455 protocol enforcement (RSV1..3 bits, minimal length encodings, masking direction, control-frame invariants, and wire `CloseCode` validation).
- **Fragmentation State Machine (`Assembler`)**: Reassembles multi-frame `Text` and `Binary` messages across `Continuation` frames while allowing interleaved `Ping` / `Pong` / `Close` control frames per RFC 6455 §5.4 and validating RFC 3629 UTF-8 across fragment boundaries.
- **Unified `Plain | Tls` Transport (`Conn`)**: `Transport{ Plain(net.TcpStream) | Tls(tls.TlsStream) }` backs both `ws://` and `wss://`. Plain reads use zero-copy `tcp.Read(buf, max)` append with in-place head-offset compaction, writes use zero-copy `io.WriteAll` on `Slice[U8]` (no `String`/`List` intermediate copies), and connections support IPv4 and bracketed IPv6 (`ws://[::1]:port/path`).
- **Secure `wss://` defaults**: `Connect` / `ConnectWithOptions` perform TLS 1.3 first (Ed25519 / X25519MLKEM768), verify certificates and hostnames by default, and reject bad certificates or hostname mismatches without ever falling back to plaintext. Custom CA PEMs are supported via `ConnectOptions.rootCaPem`.
- **`std.net.TcpStream` Client & Server**: `Connect`, `ConnectWithOptions`, `ConnectWithHeaders`, `AcceptStream`, `AcceptStreamTls`, and `AcceptUpgrade` with `SendText`, `SendBinary`, `SendBinarySlice`, `SendPing`, `SendPong`, `SendFrame`, `SendPreEncoded`, `SendPreEncodedBytes`, `SendPreEncodedBatch`, `Close`, `SetReadTimeoutMs`, `SetWriteTimeoutMs`, and `ReadEvent` (with automatic `Pong` replies to incoming `Ping` frames). Client masking keys come from a connection-scoped 512-byte OS CSPRNG pool protected by the instance-level write lock (with direct `GenerateMaskKeySecure` fallback for legacy struct literals); each connection reuses a boxed write buffer (`>256 KiB` shrinks after send) across both `ws://` and `wss://` via `Transport.WriteBytes`, and defaults to a 32 KiB socket receive chunk (`DEFAULT_RECV_CHUNK_BYTES = 32768`). Transport write failures mark the connection closed, and a failed automatic `Pong` reply shuts the connection down.
- **Zero-Alloc Encoding & Broadcast Primitives**: `MaskSliceInto`, `EncodeSliceInto`, `EncodeFrameInto`, and `EncodeServerFrameInto` append RFC 6455 wire frames directly into a caller-provided `List[U8]` (`0 allocs/op` on steady-state reuse). Server connections can broadcast pre-encoded unmasked frames to many clients with `SendPreEncoded`, `SendPreEncodedBytes` (zero-copy on both `ws://` and `wss://`), or `SendPreEncodedBatch` (coalesced single-write batching with chunking at `min(256 KiB, maxFrameBytes)`).
- **Modular layout**: `ws.lin` (core types/helpers), `mask.lin`, `handshake.lin`, `frame.lin`, `assembler.lin`, `transport.lin`, `conn.lin`, `client.lin`, `server.lin`.

## Installation

```toml
[dependencies]
"lin-community/ws" = "0.3.1"
```

```bash
lin fetch
```

`lin-community/tls` (>= 0.2.0) is fetched transitively for `wss://`; plain `ws://` and the in-memory codec require no OS TLS libraries.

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

pub fun Main() -> I64 {
	match ServeEcho() {
		.Ok(_) => 0
		.Err(e) => {
			Println("server error: " + e)
			1
		}
	}
}
```

### WebSocket Client (`ws://` and `wss://`)

```lin
import ws

fun RunClient() -> Unit ! String {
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

### TLS (`wss://`) Client & Server

```lin
import std.net
import tls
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

`Connect` / `ConnectWithHeaders` also accept `wss://` URLs using system root CAs. `ConnectOptions` fields all have defaults (old structured literals that only set `subprotocol` remain source-compatible). Bad certificates and hostname mismatches return an error before any HTTP handshake or plaintext fallback.

### Pure In-Memory Codec & Fragmentation Assembler

```lin
import ws

pub fun Main() -> I64 {
	let accept = match ws.ComputeAcceptKey("dGhlIHNhbXBsZSBub25jZQ==") {
		.Ok(k) => k
		.Err(_) => return 1
	}
	Println(accept) // s3pPLMBiTxaQ9kYGzzhZRbK+xOo=

	var assembler = ws.Assembler.New()
	_ = assembler.Feed(ws.Frame.New(false, .Text, ws.StringToBytes("Hello, ")))
	_ = assembler.Feed(ws.Frame.Ping(ws.StringToBytes("heartbeat")))
	if let .Ok(.Some(.Text(msg))) = assembler.Feed(ws.Frame.New(true, .Continuation, ws.StringToBytes("Lin!"))) {
		Println(msg) // Hello, Lin!
	}
	0
}
```

### Timeouts, Concurrent Writes, `AcceptUpgrade`, and IPv6

- `conn.SetReadTimeoutMs(ms)` / `conn.SetWriteTimeoutMs(ms)` configure socket timeouts in milliseconds (`0` disables, negative values are treated as `0`). Defaults are disabled (`0`) for plain `ws://`; `wss://` defaults to 30 s TLS handshake timeouts and `ConnectOptions.readTimeoutMs`/`writeTimeoutMs` override both.
- When `ReadEvent` hits a receive timeout it returns `Err(ws.ERR_READ_TIMEOUT)` (`"ws: read timed out"`) and leaves the connection open (`conn.IsClosed() == false`); bytes buffered for an incomplete frame are preserved so the next `ReadEvent` continues parsing. Other receive errors and EOF still close the connection.
- When a `Send*` call hits a write timeout it returns the transport error (`"tcp send timed out"`) and closes the connection via `Shutdown`, like other write failures.
- Concurrent `SendText`, `SendBinary`, `SendPing`, `SendPong`, and `SendFrame` calls on copies of the same `Conn` are serialized by an instance-level lock, so frames never interleave on the wire. Drive `ReadEvent` from a single reader coroutine.
- `ws.AcceptUpgrade(stream, req, leftover)` completes the server handshake for an accepted `net.TcpStream` whose HTTP request head was already read and parsed into `std.http.Request`. `leftover` holds any bytes read after the header terminator (`\r\n\r\n`), and they are fed into the connection's read buffer. On validation failure it writes `400 Bad Request` with `Sec-WebSocket-Version: 13`, closes the stream, and returns `Err`.
- `ws.AcceptStreamTls(tcp, serverConfig)` performs a pure-Lin TLS 1.3 server handshake first and then completes the WebSocket upgrade over the encrypted transport.
- IPv6 URLs use standard bracketed form, e.g. `ws://[::1]:9001/chat` or `wss://[::1]:9443/secure`; connections resolve via `net.Resolve` and dial via `net.TcpStream.ConnectWith`.

## Notes

- Top-level close-code constants (`ws.NORMAL_CLOSURE`, `ws.GOING_AWAY`, ...) are aliases of the canonical `ws.CloseCode.*` constants.
- `DecodeFrameAt` / `DecodeFrame` copy (and unmask) the frame payload into a fresh `List[U8]` because `Frame.payload` is an owning public `List[U8]` field. This is intentional for API compatibility; callers needing a zero-copy payload view can retain their own receive buffer and slice offsets alongside the decoded frame.
- `MaskInto` / `MaskSlice` never call `AsPtr()` on empty slices; lengths `0`, short tails, and non-8-byte-aligned offsets are covered by scalar-reference adversarial tests.
- `Transport.WriteAll` accepts `Slice[U8]`; the hot `Conn` send paths use `io.WriteAll` on `String.Bytes()` / `List[U8].AsSlice()` without intermediate copies, and plain receive uses `tcp.Read(readBuf, max)` append with in-place buffer compaction.

## Performance Baselines

Measured on Apple Silicon (`aarch64-macos`) with isolated official **Lin 0.20.2**:

### Microbenchmarks (`lin bench . --samples 5 --time 300ms`)

| Benchmark | `0.3.0` Median | `0.3.0` Throughput / Allocs | `0.3.1` Median | `0.3.1` Throughput / Allocs |
| :--- | ---: | :--- | ---: | :--- |
| `BenchWsEncodeSliceInto1KBMasked` | — | — | `1.2 us` | `809.5 MB/s` (`0 B`, `0 allocs/op`) |
| `BenchWsEncodeSliceInto64KBMasked` | — | — | `24.8 us` | `2.46 GB/s` (`0 B`, `0 allocs/op`) |
| `BenchWsMaskInto64KB` | `14.1 us` | `4.31 GB/s` (`0 B`, `0 allocs/op`) | `17.0 us` | `3.59 GB/s` (`0 B`, `0 allocs/op`) |
| `BenchWsEncodeFrame64KBMasked` | `25.5 us` | `2.40 GB/s` (`64.1 KB`, `2 allocs/op`) | `29.6 us` | `2.06 GB/s` (`64.1 KB`, `2 allocs/op`) |
| `BenchWsDecodeFrame64KBMasked` | `25.6 us` | `2.39 GB/s` (`64.0 KB`, `2 allocs/op`) | `36.6 us` | `1.67 GB/s` (`64.0 KB`, `2 allocs/op`) |

> Note: microbenchmark medians fluctuate ~10–25% across runs on a shared desktop machine; `BenchWsEncodeSliceInto1KBMasked` and `BenchWsEncodeSliceInto64KBMasked` achieve `0 B / 0 allocs/op` on steady-state buffer reuse.

### End-to-End Loopback TCP (`lin build`, default mode, `127.0.0.1`)

| Workload | `0.3.0` (`f16ab71`) | Current (`ws` perf) | Notes |
| :--- | :--- | :--- | :--- |
| 64 B Echo RTT (2,000 iters) | `187 us` avg (`5,344 req/s`) | `141 us` avg (`7,088 req/s`) | `SendBinarySlice` + 32 KiB recv chunk + boxed `maskPool` |
| 1 KB Client Stream (20,000 iters) | `53,481 msg/s` (`52 MB/s`) | `71,615 msg/s` (`69 MB/s`) | Zero-copy `WriteBytes` + reused `writeBuf` |
| 64 KB Client Stream (4,000 iters) | `6,019 msg/s` (`376 MB/s`) | `7,968 msg/s` (`498 MB/s`) | 32 KiB recv chunk (16 → 2 syscalls/frame) |
| 1 KB Server Pre-Encoded Stream (20,000 iters) | — | `85,877 msg/s` (`83 MB/s`) | `EncodeServerFrameInto` + `SendPreEncodedBytes` |
| 64 KB Server Pre-Encoded Stream (4,000 iters) | — | `8,009 msg/s` (`500 MB/s`) | Zero-copy `WriteBytes` fan-out |

## Known Limitations

- **TLS version**: `wss://` uses TLS 1.3 only (via `lin-community/tls`), with no TLS 1.2 fallback. `insecureSkipVerify` exists for explicit opt-out but defaults to `false`; verification failures never downgrade to plaintext.
- **Timeout behavior**: plain `ws://` timeouts default to disabled (`0`). A read timeout returns `Err(ws.ERR_READ_TIMEOUT)` and keeps the connection open; write timeouts (and other transport write errors) close the connection (`IsClosed() == true`). Socket timeout precision depends on the platform network poller timer.
- **Concurrent sends and reads**: concurrent writes on the same `Conn` are serialized by an instance-level lock; concurrent `ReadEvent` calls on one connection are not supported (use a single reader coroutine).
- **Subprotocol validation**: the handshake does not validate the negotiated subprotocol value.
- **Extensions**: RSV1..3 extension bits are rejected; permessage-deflate is not implemented.

## License

Apache-2.0
