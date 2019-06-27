## Description

The JsonRPC method `runRadRequest` can be used to execute a [RAD request](https://docs.witnet.io/protocol/data-requests/overview/) in order to test it functionally before deploying it in the network.

## Request Params

```json
{
  "params": {
    "radRequest": {
      "retrieve": [
          <retrieve object>, ...
      ],
      "aggregate": {
        "script": <script>
      },
      "consensus": {
        "script": <script>
      },
      "deliver": [
          <deliver object>, ...
      ],
      "not_before": <epoch>
    }
  },
  "id": 1,
  "method": "runRadRequest",
  "jsonrpc": "2.0"
}
```

Where:

- `<retrieve object>` is:
```json
{
  "script": <script>,
  "url": "<url>",
  "kind": "<method>"
}
```

- `<deliver object>` is:
```json
{
  "url": "<url>",
  "kind": "<method>"
}
```

- `<script>` is the the bytes-serialized RADON script, e.g.: `[152, 83, ...]`.
- `<url>` is an url, e.g.: `https://api.coindesk.com/v1/bpi/currentprice.json`.
- `<method>` is a supported retrieve method, e.g.: `HTTP-GET`
- `<epoch>` is an integer indicating that the data request shouldn't run before that epoch, this parameter is ignored by the this API method.

- `<length>`: Is an integer indicating how many words the mnemonic sentence should have. Must be one of these: `12`, `15`, `18`, `21` or `24`.

## Example

### Request

```json
{
  "params": {
    "radRequest": {
      "deliver": [
        {
          "url": "https://hooks.zapier.com/hooks/catch/3860543/l2awcd/",
          "kind": "HTTP-GET"
        },
        {
          "url": "https://hooks.zapier.com/hooks/catch/3860543/l1awcw/",
          "kind": "HTTP-GET"
        }
      ],
      "consensus": {
        "script": [
          145,
          146,
          102,
          32
        ]
      },
      "aggregate": {
        "script": [
          145,
          146,
          102,
          32
        ]
      },
      "retrieve": [
        {
          "script": [
            152,
            83,
            204,
            132,
            146,
            1,
            163,
            98,
            112,
            105,
            204,
            132,
            146,
            1,
            163,
            85,
            83,
            68,
            204,
            132,
            146,
            1,
            170,
            114,
            97,
            116,
            101,
            95,
            102,
            108,
            111,
            97,
            116,
            204,
            130
          ],
          "url": "https://api.coindesk.com/v1/bpi/currentprice.json",
          "kind": "HTTP-GET"
        }
      ],
      "not_before": 0
    }
  },
  "id": 1,
  "method": "runRadRequest",
  "jsonrpc": "2.0"
}
```

### Response

```json
{
  "jsonrpc": "2.0",
  "result": {
    "result": {
      "Float": {
        "value": 10930.295
      }
    }
  },
  "id": 1
}
```