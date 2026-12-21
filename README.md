# ws

Pure-Lin RFC 6455 WebSocket wire frame codec, opening handshake verifier, message fragmentation assembler, and `std.net` client/server for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **Zero dependencies**: 100% pure Lin including general FIPS 180-4 SHA-1 (`Sha1Bytes`, `Sha1Hex`) and RFC 6455 §4.2.2 `Sec-WebSocket-Accept` derivation (`ComputeAcceptKey`).
- **RFC 6455 Opening Handshake**: Client key generation (`GenerateClientKey` deterministic/custom-RNG helper and `GenerateClientKeySecure` OS CSPRNG key), HTTP/1.1 upgrade builder (`BuildClientHandshake`), server `101 Switching Protocols` response validator (`ValidateServerHandshake`), and `std.http.Request` server upgrader (`UpgradeRequest`, `UpgradeRequestWithProtocol`).
- **Streaming Wire Frame Codec**: `EncodeFrame` and incremental partial-buffer `DecodeFrame` supporting 7-bit, 16-bit (`126`), and 64-bit (`127`) payload lengths, symmetric 32-bit XOR client masking, and strict RFC 6455 protocol enforcement (RSV1..3 bits, minimal length encodings, masking direction, control-frame invariants, and wire `CloseCode` validation).
- **Fragmentation State Machine (`Assembler`)**: Reassembles multi-frame `Text` and `Binary` messages across `Continuation` frames while allowing interleaved `Ping` / `Pong` / `Close` control frames per RFC 6455 §5.4 and validating RFC 3629 UTF-8 across fragment boundaries.
- **`std.net.TcpStream` Client & Server (`Conn`)**: `Connect`, `ConnectWithHeaders`, and `AcceptStream` with `SendText`, `SendBinary`, `SendPing`, `SendPong`, `Close`, and `ReadEvent` (with automatic `Pong` replies to incoming `Ping` frames). Client masking keys are drawn from the OS CSPRNG (`GenerateMaskKeySecure`) through a mutex-guarded 4 KiB refillable buffer (one syscall per 1024 frames, distinct 4-byte slices, no predictable-PRNG fallback); transport write failures mark the connection closed, and a failed automatic `Pong` reply shuts the connection down.

## Installation

```toml
[dependencies]
"lin-community/ws" = "0.1.0"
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

## Notes

- Top-level close-code constants (`ws.NORMAL_CLOSURE`, `ws.GOING_AWAY`, ...) are aliases of the canonical `ws.CloseCode.*` constants.
- `DecodeFrameAt` / `DecodeFrame` copy (and unmask) the frame payload into a fresh `List[U8]` because `Frame.payload` is an owning public `List[U8]` field. This is intentional for API compatibility; callers needing a zero-copy payload view can retain their own receive buffer and slice offsets alongside the decoded frame.

## Known Limitations

- **Plaintext transport only**: supports `ws://` connections; `wss://` (TLS) is not implemented.
- **No connection timeouts**: `Conn` does not provide read or write timeouts.
- **Concurrent sends**: `SendFrame` is not internally locked; concurrent sends on one `Conn` can interleave frames on the wire.
- **Subprotocol validation**: the handshake does not validate the negotiated subprotocol value.

## License

Apache-2.0
