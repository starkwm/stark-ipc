<p align="center">
    <img src="docs/stark-ipc-banner.png" alt="stark-ipc" width="600">
</p>

# StarkIPC

Swift library for JSON messaging over Unix sockets on macOS.

## Requirements

- macOS 26 or later
- Swift 6.4 or later

## Installation

Add `stark-ipc` to your `Package.swift` dependencies and link `StarkIPC` to your target:

```swift
dependencies: [
  .package(url: "https://github.com/starkwm/stark-ipc.git", from: "0.0.6")
]
```

```swift
.product(name: "StarkIPC", package: "stark-ipc")
```

## Usage

### Start a server

Create and keep the server in your application. Supply a request handler and a response for errors:

```swift
import Foundation
import StarkIPC

let path = FileManager.default.temporaryDirectory
  .appendingPathComponent("example.sock").path

let server = SocketServer<ControlRequest, ControlResponse>(
  path: path,
  errorResponse: { error in
    ControlResponse(ok: false, error: error.localizedDescription)
  },
  handler: { request in
    switch request.command {
    case "ping":
      SocketReply(ControlResponse(value: .string("pong")))
    default:
      SocketReply(ControlResponse(ok: false, error: "Unknown command"))
    }
  }
)
try server.start()
```

The server accepts one request per connection. Call `server.stop()` to close connections and release the socket.

### Send a request

Connect to the same socket path from another process:

```swift
import Foundation
import StarkIPC

let path = FileManager.default.temporaryDirectory
  .appendingPathComponent("example.sock").path

let client = try SocketClient(path: path)
try client.send(ControlRequest(command: "ping"))
let response = try client.receive(ControlResponse.self)
```

The client is synchronous. Use each instance from one caller. Use `receiveLine()` to read the original JSON bytes instead of decoding a response.

For subscriptions, return a `SocketReply` with `keepOpen: true` and send updates with `server.publish(_:)`. Create the client with `streaming: true` to disable its receive timeout, then receive each update on the same connection.

`ControlRequest`, `ControlResponse`, and `JSONValue` provide a shared message format. You can also use your own request and response types. Server requests must conform to `Decodable & Sendable`, and responses to `Encodable & Sendable`.

## Documentation

Browse the [documentation index](docs/index.md):

- [Getting started](docs/getting-started.md): requirements and package setup.
- [Connections and subscriptions](docs/connections.md): message framing, connection lifetime, timeouts, and limits.
- [API reference](docs/api/index.md): public types, methods, and transport behaviour.

## Development

```sh
make lint
make test
```

Run `make format` to format source files.

## License

BSD 3-Clause. See [LICENSE](LICENSE).
