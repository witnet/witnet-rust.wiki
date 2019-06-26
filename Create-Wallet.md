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