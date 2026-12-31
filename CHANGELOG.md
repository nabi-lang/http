# Changelog

All notable changes to this package. Versions follow semver, independent of the Nabi toolchain.

## 0.2.3 (2026-12-31)

- A server answers a request without a body in the task of its connection
  instead of one of its own, and answers about twice as many requests a
  second.
- A body received from a connection and given to `decode_body` or
  `encode_body` is no longer cut short when the function that did so returns
  before it is read.

## 0.2.2 (2026-12-30)

- `Request::peer`: the address a server got the request from, over
  HTTP/1.1 and HTTP/2.
- A connection is read into one buffer instead of a new one for each read:
  a server answers about a quarter more requests per second.
- With Nabi 0.2.18 a server no longer slows down and uses more memory with
  every request on a kept-alive connection.

## 0.2.1 (2026-12-11)

- WebSocket (RFC 6455) on the client (`ws::connect`, `Client::websocket`,
  ws:// and wss://) and the server (`ws::upgrade`): fragmentation,
  ping/pong, the closing handshake, UTF-8 checks and size limits.
- Content-Encoding: the client asks for gzip and deflate and decodes them
  (`ClientConfig::decompress`, on by default); the server compresses
  text-like responses with `ServerConfig::compression`.
- multipart/form-data: `Form` and `Request::multipart` build bodies;
  `multipart::Reader` and `multipart::parse` read them, with limits.
- The `compress` package is now a dependency.

## 0.2.0 (2026-12-10)

- Builds with the Nabi 0.2 series (`toolchain: "0.2"`). Projects on 0.1
  keep resolving the 0.1 releases.

## 0.1.0 (unreleased)

First release.

- HTTP/1.1 (RFC 9110 / 9112) and HTTP/2 (RFC 9113, HPACK RFC 7541), over
  plaintext or TLS 1.3, on `std::net` with no other dependencies.
- Message model: `Request`, `Response`, `Method`, `StatusCode`, `HeaderMap`,
  `Body`, `Uri` with percent and form encoding, cookies (`SetCookie`).
- `Client` with connection pooling, and `get` for one request.
- Async `Server`: one `async fn(Request) -> Response` handler, through
  `serve` / `serve_tls`.
- Strict parsing where leniency would allow request smuggling or response
  splitting.
- Features `http1`, `http2` and `tls`, all on by default.
- Needs Nabi 0.1 or later.
