# ws

Pure-Lin RFC 6455 WebSocket wire frame codec, opening handshake verifier, message fragmentation assembler, and `std.net` client/server for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **Zero dependencies**: 100% pure Lin including general FIPS 180-4 SHA-1 (`Sha1Bytes`, `Sha1Hex`) and RFC 6455 §4.2.2 `Sec-WebSocket-Accept` derivation (`ComputeAcceptKey`).
- **RFC 6455 Opening Handshake**: Client key generation (`GenerateClientKey` deterministic/custom-RNG helper and `GenerateClientKeySecure` OS CSPRNG key), HTTP/1.1 upgrade builder (`BuildClientHandshake`), server `101 Switching Protocols` response validator (`ValidateServerHandshake`), and `std.http.Request` server upgraders (`UpgradeRequest`, `UpgradeRequestWithProtocol`, `AcceptUpgrade`).
- **Streaming Wire Frame Codec**: `EncodeFrame` and incremental partial-buffer `DecodeFrame` supporting 7-bit, 16-bit (`126`), and 64-bit (`127`) payload lengths, symmetric 32-bit XOR client masking, and strict RFC 6455 protocol enforcement (RSV1..3 bits, minimal length encodings, masking direction, control-frame invariants, and wire `CloseCode` validation).
- **Fragmentation State Machine (`Assembler`)**: Reassembles multi-frame `Text` and `Binary` messages across `Continuation` frames while allowing interleaved `Ping` / `Pong` / `Close` control frames per RFC 6455 §5.4 and validating RFC 3629 UTF-8 across fragment boundaries.
- **`std.net.TcpStream` Client & Server (`Conn`)**: `Connect`, `ConnectWithHeaders`, `AcceptStream`, and `AcceptUpgrade` with `SendText`, `SendBinary`, `SendPing`, `SendPong`, `SendFrame`, `Close`, `SetReadTimeoutMs`, `SetWriteTimeoutMs`, and `ReadEvent` (with automatic `Pong` replies to incoming `Ping` frames). Client masking keys are drawn directly from the OS CSPRNG (`GenerateMaskKeySecure`, no predictable-PRNG fallback); concurrent writes on copies of one connection are serialized by an instance-level lock; transport write failures mark the connection closed, and a failed automatic `Pong` reply shuts the connection down.

## Installation

```toml
[dependencies]
"lin-community/ws" = "0.2.0"
```

```bash
lin fetch
```

## Usage

### WebSocket Echo Server (`std.net`)

```lin
import std.net
import ws

fun ServeEcho() -> Unit ! String {
	var listener = try net.TcpListener.Listen("127.0.0.1", 9001)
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
	.Ok(.())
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

### WebSocket Client (`std.net`)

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

pub fun Main() -> I64 {
	match RunClient() {
		.Ok(_) => 0
		.Err(e) => {
			Println("client error: " + e)
			1
		}
	}
}
```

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

### Timeouts, Concurrent Writes, and `AcceptUpgrade`

- `conn.SetReadTimeoutMs(ms)` / `conn.SetWriteTimeoutMs(ms)` configure TCP socket timeouts in milliseconds (`0` disables, negative values are treated as `0`). Defaults are disabled (`0`).
- When `ReadEvent` hits a receive timeout it returns `Err(ws.ERR_READ_TIMEOUT)` (`"ws: read timed out"`) and leaves the connection open (`conn.IsClosed() == false`); bytes buffered for an incomplete frame are preserved so the next `ReadEvent` continues parsing. Other receive errors and EOF still close the connection.
- When a `Send*` call hits a write timeout it returns the transport error (`"tcp send timed out"`) and closes the connection via `Shutdown`, like other write failures.
- Concurrent `SendText`, `SendBinary`, `SendPing`, `SendPong`, and `SendFrame` calls on copies of the same `Conn` are serialized by an instance-level lock, so frames never interleave on the wire. Drive `ReadEvent` from a single reader coroutine.
- `ws.AcceptUpgrade(stream, req, leftover)` completes the server handshake for an accepted `net.TcpStream` whose HTTP request head was already read and parsed into `std.http.Request`. `leftover` holds any bytes read after the header terminator (`\r\n\r\n`), and they are fed into the connection's read buffer. On validation failure it writes `400 Bad Request` with `Sec-WebSocket-Version: 13`, closes the stream, and returns `Err`.

## Notes

- Top-level close-code constants (`ws.NORMAL_CLOSURE`, `ws.GOING_AWAY`, ...) are aliases of the canonical `ws.CloseCode.*` constants.
- `DecodeFrameAt` / `DecodeFrame` copy (and unmask) the frame payload into a fresh `List[U8]` because `Frame.payload` is an owning public `List[U8]` field. This is intentional for API compatibility; callers needing a zero-copy payload view can retain their own receive buffer and slice offsets alongside the decoded frame.

## Known Limitations

- **Plaintext transport only**: supports `ws://` connections; `wss://` (TLS) is not supported and is planned for `ws` 0.3.0 (terminate TLS in front, e.g. with a reverse proxy).
- **Timeout behavior**: timeouts default to disabled (`0`). A read timeout returns `Err(ws.ERR_READ_TIMEOUT)` and keeps the connection open; write timeouts (and other transport write errors) close the connection (`IsClosed() == true`). Socket timeout precision depends on the platform network poller timer.
- **Concurrent sends and reads**: concurrent writes on the same `Conn` are serialized by an instance-level lock; concurrent `ReadEvent` calls on one connection are not supported (use a single reader coroutine).
- **Subprotocol validation**: the handshake does not validate the negotiated subprotocol value.

## License

Apache-2.0
