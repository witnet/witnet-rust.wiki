This page documents the configuration params one could tweak for running a wallet instance.

## Params

### `testnet = <true | false>`

*Default:* `false`

Whether or not this wallet runs in *testnet* mode or not. Running in testnet mode implies that the generated addresses are prefixed with *twit* (and **not wit**), and that the connected node, if configured, is running in testnet.

### `server_addr = "<host>:<port>"`

*Default:* `"127.0.0.1:11212"`

### `db_path = "<local path>"`

*Default:* `"$HOME/.local/share/witnet"`

### `db_file_name = "<filename>"`

*Default:* `"witnet_wallet.db"

### `db_encrypt_hash_iterations = <number>`

*Default:* `10000`

### `db_encrypt_iv_length = <number>`

*Default:* `16`

### `db_encrypt_salt_length = <number>`

*Default:* `32`

### `seed_password = [<bytes>]`

*Default:* `[]`

### `master_key_salt = [<bytes>]`

*Default:* `[66, 105, 116, 99, 111, 105, 110, 32, 115, 101, 101, 100]`

### `id_hash_iterations = <number>`

*Default:* `4096`

### `id_hash_function = "<name>"`

*Default:* `Sha256`

### `session_expires_in = <number>`

*Default:* `3200`

### `requests_timeout = <number>`

*Default:* `60000`
