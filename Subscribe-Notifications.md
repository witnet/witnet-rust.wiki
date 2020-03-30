## Description

Use this method to subscribe to update events related to your session wallets.

## Request Params

```json
{
  "sessionId": "<session id>"
}
```

Where:

- `<session id>`: *String*. The session ID assigned to you when you unlocked the wallet. See [unlockWallet](https://github.com/witnet/witnet-rust/wiki/Unlock-Wallet)

## Example

### Request

```json
{
  "params": {
    "sessionId": "9fa1d779afea88a29768dd05647e37b2f64fc103c1081b0ee9e62fb283f5cd02"
  },
  "method": "subscribe_notifications",
  "id": "1",
  "jsonrpc": "2.0"
}
```

### Response

```json
{
  "id": "1",
  "result": "9fa1d779afea88a29768dd05647e37b2f64fc103c1081b0ee9e62fb283f5cd02",
  "jsonrpc": "2.0"
}
```

Where:
- `result`: Subscription id that you can use to unsubscribe from notifications. See [`unsubscribeNotifications`](https://github.com/witnet/witnet-rust/wiki/Unsubscribe-Notifications)