## Description

The JsonRPC method `createMnemonics` is used to generate a [BIP39 mnemonic sentence](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki) that can be used to generate a new [HD wallet](https://en.bitcoinwiki.org/wiki/Deterministic_wallet).

## Request Params

```json
{
    "length": <length>
}
```

Where:

- `<length>`: Is an integer indicating how many words the mnemonic sentence should have. Must be one of these: `12`, `15`, `18`, `21` or `24`.

## Example

### Request

```json
{
  "jsonrpc": "2.0",
  "method": "create_mnemonics",
  "params": {
    "length": 12
  },
  "id": "1"
}
```

### Response

```json
{
  "jsonrpc": "2.0",
  "result": {
    "mnemonics": "day voice lake monkey suit bread occur own cattle visit object ordinary"
  },
  "id": "1"
}
```