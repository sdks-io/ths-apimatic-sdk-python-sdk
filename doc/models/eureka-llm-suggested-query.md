
# Eureka Llm Suggested Query

*This model accepts additional fields of type Any.*

## Structure

`EurekaLlmSuggestedQuery`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `query` | `str` | Optional | NL query that can be run using spotter aka natural language search to get an AI generated answer. |
| `worksheet_id` | `str` | Optional | Unique identifier of the worksheet on which this query can be run on. |
| `worksheet_name` | `str` | Optional | Display name of the worksheet on which this query can be run on. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "query": "query8",
  "worksheetId": "worksheetId2",
  "worksheetName": "worksheetName8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

