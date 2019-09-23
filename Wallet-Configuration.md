This page documents the configuration params one could tweak for running a wallet instance.

## Params

### `testnet = <true | false>`

*Default:* `false`

Whether or not this wallet runs in *testnet* mode or not. Running in testnet mode implies that the generated addresses are prefixed with *twit* (and **not wit**), and that the connected node, if configured, is running in testnet.

### `server_addr = "<host>:<port>"`

*Default:* `"127.0.0.1:11212"`

The address of the Websockets server that exposes a JSON-RPC Api that can be used by clients of the wallet.

### `db_path = "<local path>"`

*Default:* `"$HOME/.local/share/witnet"`

Path where the database file (see `db_file_name` config param) is going to be stored. The default value depends on your platform:
            
- `$XDG_DATA_HOME/witnet/wallet.db` on **Gnu/Linux**
- `$HOME/Libary/Application\ Support/witnet/wallet.db` on **MacOS**
- `{FOLDERID_LocalAppData}/witnet/wallet.db` on **Windows**
            
If one of the above directories cannot be determined, the current path will be used.

### `db_file_name = "<filename>"`

*Default:* `"witnet_wallet.db"

The name to use for the directory representing the database.

### `db_encrypt_hash_iterations = <number>`

*Default:* `10000`

The number of hash iterations to use when deriving the key that will encrypt the data stored in the database.

### `db_encrypt_iv_length = <number>`

*Default:* `16`

The length of the initialization vector to use when deriving the key that will encrypt the data stored in the database.

### `db_encrypt_salt_length = <number>`

*Default:* `32`

The length of the [salt](https://en.wikipedia.org/wiki/Salt_(cryptography)) to use when deriving the key that will encrypt the data stored in the database.


### `seed_password = [<bytes>]`

*Default:* `[]`

Password used to protect the Mnemonics used to derive the seeds of the generated HD-Wallets. See [BIP 39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki)

### `master_key_salt = [<bytes>]`

*Default:* `[66, 105, 116, 99, 111, 105, 110, 32, 115, 101, 101, 100]`

The salt used when generating the seed used for the generated HD-Wallets.

### `id_hash_iterations = <number>`

*Default:* `4096`

### `id_hash_function = "<name>"`

*Default:* `Sha256`

### `session_expires_in = <number>`

*Default:* `3200`

Number of seconds after which a client session expires.

### `requests_timeout = <number>`

*Default:* `60000`

The timeout for requests sent from the wallet to the node.
