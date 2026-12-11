# http

[![CI](https://github.com/nabi-lang/http/actions/workflows/ci.yml/badge.svg)](https://github.com/nabi-lang/http/actions/workflows/ci.yml) [![packages.nabi-lang.org](https://img.shields.io/github/v/tag/nabi-lang/http?label=packages.nabi-lang.org&sort=semver)](https://packages.nabi-lang.org/packages/http) [![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](#license)

HTTP/1.1 and HTTP/2 for Nabi: a message model, a pooling client and an async
server, over plaintext or TLS 1.3, with WebSocket, gzip / deflate
Content-Encoding and `multipart/form-data`. Built on `std::net`; compression
comes from the official `compress` package. Parsing is strict where leniency
would allow request smuggling or response splitting.

## Add it

```sh
nabi add http
```

Needs Nabi 0.2 or later.

Features `http1`, `http2` and `tls` are on by default; turn off what you do not
need with `default_features: false`.

## Usage

```nabi,norun
// One-off request with a default client.
async fn main() throws {
    let r = try await http::get("http://example.com/");
    println(f"{r.status} {r.headers.get("content-type") ?? "-"}");
    println(try await r.body.text());
}
```

The server is router-free: one `async fn(Request) -> Response` handler, served
with `http::serve` / `http::serve_tls`. See the API docs for the client, server
and TLS details.

### WebSocket

`http::ws` speaks RFC 6455 over `ws://` and `wss://`. A handler accepts an
upgrade with `ws::upgrade`; the session function then owns the socket:

```nabi,norun
async fn echo(ws: http::ws::WebSocket) {
    loop {
        let got = try await ws.recv() catch _ { return; };
        match got ?? { return; } {
            http::ws::Message::Text(t) => { let _ = try? await ws.send_text(t); },
            http::ws::Message::Binary(b) => { let _ = try? await ws.send_binary(b); },
            _ => {},
        }
    }
}

async fn handler(req: http::Request) -> http::Response {
    if http::ws::is_upgrade(req) { return http::ws::upgrade(req, echo); }
    http::Response::text("hello")
}

async fn main() throws {
    let ws = try await http::ws::connect("ws://127.0.0.1:8080/");
    try await ws.send_text("ping");
    println(f"{try await ws.recv():?}");
    try await ws.close();
}
```

Pings are answered, fragments reassembled, text checked for UTF-8 and sizes
limited (`ws::Config`); a protocol error closes the connection with the
matching close code.

### Compression

The client sends `Accept-Encoding: gzip, deflate` and decodes such responses
as they are read; `ClientConfig { decompress: false }` turns that off. A server
compresses text-like responses when asked:

```nabi,norun
async fn main() throws {
    let cfg = http::ServerConfig { compression: http::encoding::Compression { level: 6u32 } };
    let s = try http::Server::bind("127.0.0.1:8080", handler, cfg);
    try await s.run();
}

async fn handler(_req: http::Request) -> http::Response { http::Response::text("x".repeat(4096)) }
```

### Forms with files

```nabi,norun
async fn main() throws {
    let form = http::multipart::Form::new()
        .text("title", "report")
        .file("file", "report.csv", "text/csv", "a,b\n1,2\n".as_bytes().to_list());
    let r = try await http::Client::new().send((try http::Request::post("http://127.0.0.1:8080/upload")).multipart(form));
    println(f"{r.status}");
}

// On the server, one part at a time within `multipart::Limits`.
async fn upload(req: http::Request) -> http::Response {
    let r = try http::multipart::Reader::new(req) catch e: http::HttpError {
        return http::Response::text(e.message).with_status(http::StatusCode::UNSUPPORTED_MEDIA_TYPE);
    };
    let n = 0;
    while let p: http::multipart::Part = try await r.next() catch _ { return http::Response::text("bad form").with_status(http::StatusCode::BAD_REQUEST); } {
        n += p.data.len();
    }
    http::Response::text(f"{n} bytes")
}
```

## Docs

https://docs.nabi-lang.org/packages/http/latest

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at
your option.
