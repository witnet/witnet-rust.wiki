## Description

The JsonRPC method `unlockWallet` is used to *unlock* the wallet with the specified id. What does it mean to *unlock a wallet*? It means that the decryption key for that wallet will be hold in memory until the wallet is locked again. As long as a wallet is unlocked, you can operate it without having to supply the password again using the session id until it expires, and its state can be automatically updated with the information received from the Witnet network (through the connected Witnet node - see [Wallet configuration](https://github.com/witnet/witnet-rust/wiki/Wallet-Configuration)).

## Request Params

```json
{
  "walletId": "<wallet id>",
  "password": "<password>",
}
```

Where:

- `<wallet id>`: *String*. Is the ID associated to the wallet. See [getWalletInfos](https://github.com/witnet/witnet-rust/wiki/Get-Wallet-Infos).
- `<password>`: *String*. The password that unlocks the wallet.

## Example

### Request

```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "method": "unlock_wallet",
  "params": {
    "walletId": "389a3fa3a1feb8fd8cdc61748ac17dce0aeef39ff9634dec9c20ece69105c264",
    "password": "12345678"
  }
}
```

### Response

```json
{
  "jsonrpc": "2.0",
  "result": {
    "sessionId": "8af3ab77054d05c5059b006c8fa285e0e44c2f90a13fecf1ba62f4d06856b11b"
  },
  "id": "1"
}
```