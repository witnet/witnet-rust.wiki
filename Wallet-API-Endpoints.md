The wallet exposes a [Websockets](https://en.wikipedia.org/wiki/WebSocket) server exposing a [JSON-RPC 2.0](https://www.jsonrpc.org/specification) API.

By default, the wallet server runs at `127.0.0.1:11212` so that's the address you need to use in order to connect to it.

## Wallet API Methods

- [`create_mnemonics`](Create-Mnemonics)
- [`create_wallet`](Create-Wallet)
- [`unlock_wallet`](Unlock-Wallet)
- [`run_rad_request`](Run-Rad-Request)
- [`close_session`](Close-Session)
- [`subscribe_notifications`](Subscribe-Notifications)
- [`unsubscribe_notifications`](Unsubscribe-Notifications)