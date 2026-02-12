
# Input Eureka Nls Request

*This model accepts additional fields of type Any.*

## Structure

`InputEurekaNlsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `agent_version` | `int` | Optional | Cluster version like 10.4.0.cl, 10.5.0.cl, so on. |
| `bypass_cache` | `bool` | Optional | If true, results are not returned from cache & calculated every time. Can incur high costs & latency. |
| `instructions` | `List[str]` | Optional | User specific instructions for processing the @query. |
| `query` | `str` | Optional | User query which is a topical/goal oriented question that needs to be broken down into smaller simple analytical questions. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "agentVersion": 224,
  "bypassCache": false,
  "instructions": [
    "instructions9",
    "instructions0",
    "instructions1"
  ],
  "query": "query2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

