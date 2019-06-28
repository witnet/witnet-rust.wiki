## Description

The JsonRPC method `unlockWallet` is used to *unlock* the wallet with the specified id. What does it mean to *unlock a wallet*, it means that the decryption key for that wallet will be hold in memory until the wallet is locked again. As long as a wallet is unlocked, you can operate it without having to supply the password again and its state can be automatically updated with the information received from the Witnet network (through the connected Witnet node - see [Wallet configuration](https://github.com/witnet/witnet-rust/wiki/Wallet-Configuration)).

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