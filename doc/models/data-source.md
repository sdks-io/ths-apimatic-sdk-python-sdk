
# Data Source

*This model accepts additional fields of type Any.*

## Structure

`DataSource`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `confidence` | `float` | Optional | Confidence score for the data source suggestion. |
| `details` | [`EntityHeader`](../../doc/models/entity-header.md) | Optional | - |
| `reasoning` | `str` | Optional | LLM reasoning for the data source. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "confidence": 139.34,
  "details": {
    "description": "description0",
    "data_source_name": "data_source_name0",
    "data_source_identifier": "data_source_identifier6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "reasoning": "reasoning6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

