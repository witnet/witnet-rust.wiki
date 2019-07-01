The Witnet Wallet API uses the [JsonRPC 2.0](https://www.jsonrpc.org/specification) protocol to receive requests and respond to clients.

Apart from the standard errors:

| code             | message          | meaning                                                                                               |
|------------------|------------------|-------------------------------------------------------------------------------------------------------|
| -32700           | Parse error      | Invalid JSON was received by the server. An error occurred on the server while parsing the JSON text. |
| -32600           | Invalid Request  | The JSON sent is not a valid Request object.                                                          |
| -32601           | Method not found | The method does not exist / is not available.                                                         |
| -32602           | Invalid params   | Invalid method parameter(s).                                                                          |
| -32603           | Internal error   | Internal JSON-RPC error.                                                                              |
| -32000 to -32099 | Server error     | Reserved for implementation-defined server-errors.                                                    |

the API may respond with three additional errors more, and extends the `Invalid params` response.

## `Invalid params` extension

This extensions adds an additional `data` field to the standard error response containing a `schema` field that links to the wiki page describing the schema for the expected params, e.g.:

```json
{
  "code": -32602,
  "message": "Invalid params: invalid type: null, expected struct CreateMnemonicsRequest.",
  "data": {
    "schema": "https://github.com/witnet/witnet-rust/wiki/Create-Mnemonics"
  }
}
```

Ideally this schema could be automatically generated, but we haven't found yet a way of doing it that we are happy with.

## Additional errors

The API might respond with these additional errors.

Apart from the standard errors:

| code | message          | meaning                                                         |
|------|------------------|-----------------------------------------------------------------|
| 400  | Validation Error | The request is formed correctly but some fields are not valid.  |
| 401  | Unauthorized     | You need to authenticate, that is, you need a session id.       |
| 402  | Forbidden        | You have a session id but it cannot operate the given wallet.   |
| 500  | Internal Error   | There was an unexpected error. This is probably a software bug. |
| 510  | Node Error       | Internal error in the context of talking to the node.           |

### 1. Internal error

It means things went south and something we cannot handle happened, say: database files corrupted, network connection unavailable, or a bug. Here's an example of how such error looks like:

```json
{
  "jsonrpc": "2.0",
  "error": {
    "code": 500,
    "message": "Internal error",
    "data": {
      "cause": "Storage error: failed to deserialize value from bincode: tag for enum is not valid, found 30"
    }
  },
  "id": "<request id>"
}
```

### 2. Node error

It is similar to the `Internal error` above, but in the context of talking to a node, say: the node is not reachable, or a request to the node could not be sent, etc.

```json
{
  "jsonrpc": "2.0",
  "error": {
    "code": 510,
    "message": "Node error",
    "data": {
      "cause": "Request timeout"
    }
  },
  "id": "<request id>"
}
```

### 3. Validation error

Used for telling the client why its syntactically correct request isn't valid.

For example, in the `createMnemonics` method, how many words the sentence should contain must be specified, but if the value used isn't one of the valid values, a validation error response is sent back indicating about the error:

Request:

```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "method": "createMnemonics",
  "params": {
    "length": 9
  }
}
```

Validation error response:

```json
{
  "jsonrpc": "2.0",
  "error": {
    "code": 400,
    "message": "Validation Error",
    "data": [
      [
        "length",
        "Invalid Mnemonics Length. Must be 12, 15, 18, 21 or 24"
      ]
    ]
  },
  "id": "1"
}
```