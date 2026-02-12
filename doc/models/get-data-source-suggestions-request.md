
# Get Data Source Suggestions Request

*This model accepts additional fields of type Any.*

## Structure

`GetDataSourceSuggestionsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `query` | `str` | Required | User query used to suggest data sources. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "query": "query8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

