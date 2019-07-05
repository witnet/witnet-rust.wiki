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
  "id": "1",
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