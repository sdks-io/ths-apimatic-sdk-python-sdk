
# Eureka Llm Decompose Query Response

*This model accepts additional fields of type Any.*

## Structure

`EurekaLlmDecomposeQueryResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `decomposed_queries` | [`List[EurekaLlmSuggestedQuery]`](../../doc/models/eureka-llm-suggested-query.md) | Optional | List of analytical questions that can be run on their respective worksheet/data sources. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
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
}
```

