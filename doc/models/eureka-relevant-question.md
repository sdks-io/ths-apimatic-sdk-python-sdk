
# Eureka Relevant Question

*This model accepts additional fields of type Any.*

## Structure

`EurekaRelevantQuestion`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `query` | `str` | Optional | NL query that can be run using spotter aka natural language search to get an AI generated answer. |
| `data_source_identifier` | `str` | Optional | Unique identifier of the data source on which this query can be run on. |
| `data_source_name` | `str` | Optional | Display name of the data source on which this query can be run on. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "query": "query8",
  "data_source_identifier": "data_source_identifier4",
  "data_source_name": "data_source_name8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

