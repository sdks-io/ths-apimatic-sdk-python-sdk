
# Eureka Decompose Query Response

*This model accepts additional fields of type Any.*

## Structure

`EurekaDecomposeQueryResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `decomposed_query_response` | [`EurekaLlmDecomposeQueryResponse`](../../doc/models/eureka-llm-decompose-query-response.md) | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "decomposedQueryResponse": {
    "decomposedQueries": [
      {
        "query": "query2",
        "worksheetId": "worksheetId6",
        "worksheetName": "worksheetName4",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "query": "query2",
        "worksheetId": "worksheetId6",
        "worksheetName": "worksheetName4",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

