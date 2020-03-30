## Description

The JsonRPC method `lockWallet` is used to *lock* the wallet with the specified id and close the active session. What does it mean to *lock a wallet*? It means that the decryption key for that wallet that is being hold in memory is forgotten and the Wallet server will be unable to update that wallet information until it is unlocked again.

## Request Params

```json
{
  "walletId": "<wallet id>",
  "sessionId": "<session id>"
}
```

Where:

- `<wallet id>`: *String*. Is the ID associated to the wallet. See [getWalletInfos](https://github.com/witnet/witnet-rust/wiki/Get-Wallet-Infos).
- `<session id>`: *String*. The session ID assigned to you when you unlocked the wallet. See [unlockWallet](https://github.com/witnet/witnet-rust/wiki/Unlock-Wallet)

## Example

### Request

```json
{
  "params": {
    "walletId": "81ccbf4548cfeba37cef93dc64e7f0d8fb410e3967bb40160a36aa362943c520",
    "sessionId": "9fa1d779afea88a29768dd05647e37b2f64fc103c1081b0ee9e62fb283f5cd02"
  },
  "method": "lock_wallet",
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