## Description

The JsonRPC method `createWallet` is used to generate a new Master Key for an empty [HD wallet](https://en.bitcoinwiki.org/wiki/Deterministic_wallet) that is stored encrypted in the file system.

## Request Params

```json
{
    "name": "<name>",
    "caption": "<caption>",
    "password": "<password>",
    "seedSource": "<seedSource>",
    "seedData": "<seedData>",
}
```

Where:

- `<name>`: Is a human-friendly name for your the wallet. This param is optional.
- `<caption>`: Is a human-friendly caption for your the wallet. This param is optional.
- `<password>`: Is the password that will seed the key used to encrypt the wallet in the file system. The password must have at least eight characters.
- `<seedSource>`: Must be `mnemonics` or `xprv` and determines how the HD wallet master key will be generated from the data sent in the `seedData` param.
- `<seedData>`: The data used for generating the new HD wallet master key.

## Example

### Request

```json
{
  "id": "<jsonrpc request id>",
  "params": {
    "seedData": "exotic demand way fatigue skull poverty happy divide scrub seed jeans novel",
    "seedSource": "mnemonics",
    "password": "12345678",
  },
  "method": "createWallet",
  "jsonrpc": "2.0"
}
```

### Response

```json
{
  "jsonrpc": "2.0",
  "result": {
    "walletId": "6c344625884c2f910065ab170dc18ad3cbbc03c7234507c7c22dbd78e3b26667"
  },
  "id": "<jsonrpc request id>"
}
```