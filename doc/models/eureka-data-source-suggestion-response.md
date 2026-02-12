
# Eureka Data Source Suggestion Response

*This model accepts additional fields of type Any.*

## Structure

`EurekaDataSourceSuggestionResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data_sources` | [`List[DataSource]`](../../doc/models/data-source.md) | Optional | List of data sources suggested. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "data_sources": [
    {
      "confidence": 244.82,
      "details": {
        "description": "description0",
        "data_source_name": "data_source_name0",
        "data_source_identifier": "data_source_identifier6",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "reasoning": "reasoning2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "confidence": 244.82,
      "details": {
        "description": "description0",
        "data_source_name": "data_source_name0",
        "data_source_identifier": "data_source_identifier6",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "reasoning": "reasoning2",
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

