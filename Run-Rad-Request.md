## Description

The JsonRPC method `runRadRequest` can be used to execute a [RAD request](https://docs.witnet.io/protocol/data-requests/overview/) in order to test it functionally before deploying it on the network.

## Request Params

```json
{
  "params": {
    "radRequest": {
      "retrieve": [
          <retrieve object>, ...
      ],
      "aggregate": {
        "filters": [<filter object>, ...],
        "reducer": <reducer>
      },
      "tally": {
        "filters": [<filter object>, ...],
        "reducer": <reducer>
      },
      "time_lock": <epoch>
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
  "kind": "<method>",
  "url": "<url>",
  "script": <script>
}
```

- `<filter object>` is:
```json
{
  "op": "<filter operator>",
  "args": "[<filter arguments>]"
}
```

- `<script>` is the the bytes-serialized RADON script, e.g.: `[152, 83, ...]`.
- `<url>` is an url, e.g.: `https://api.coindesk.com/v1/bpi/currentprice.json`.
- `<method>` is a supported retrieve method, e.g.: `HTTP-GET`
- `<epoch>` is an integer indicating that the data request shouldn't run before that epoch, this parameter is ignored by the this API method.
- `<filter operator>` is an integer indicating the operator to be used for the filter operation.
- `<filter arguments>` is an array of bytes representing the arguments used in the aforementioned filter operator.

## Example

### Request

```json
{
  "params": {
    "radRequest": {
        "time_lock": 0,
        "retrieve": [
          {
            "kind": "HTTP-GET",
            "url": "https://csrng.net/csrng/csrng.php?min=0&max=100",
            "script": [
              131,
              24,
              118,
              130,
              24,
              24,
              0,
              130,
              24,
              100,
              102,
              114,
              97,
              110,
              100,
              111,
              109
            ]
          }
        ],
        "aggregate": {
          "filters": [],
          "reducer": 3
        },
        "tally": {
          "filters": [
            {
              "op": 5,
              "args": [
                249,
                60,
                0
              ]
            }
          ],
          "reducer": 3
        }
  },
  "id": 1,
  "method": "run_rad_request",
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