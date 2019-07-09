## Description

Use this method to unsubscribe to update events related to your session wallets.

## Request Params

```json
["<subscription id>"]
```

Where:

- `<subscription id>`: The subscription id you received when you subscribed. See [`subscribeNotifications`](https://github.com/witnet/witnet-rust/wiki/Subscribe-Notifications)

## Example

### Request

```json
{
  "params": [1],
  "method": "unsubscribeNotifications",
  "id": "c3f1a347a4b0bfac9ed4ac1a8b93bce1ae13606be427b81dafad05716b30a9c4",
  "jsonrpc": "2.0"
}
```

### Response

```json
{
  "id": "1",
  "result": null,
  "jsonrpc": "2.0"
}
```