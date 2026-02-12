
# Fetch Liveboard Sql Query Request

*This model accepts additional fields of type Any.*

## Structure

`FetchLiveboardSqlQueryRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata_identifier` | `str` | Required | ID or name of the Liveboard. |
| `visualization_identifiers` | `List[str]` | Optional | Unique ID or name of visualizations. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_identifier": "metadata_identifier8",
  "visualization_identifiers": [
    "visualization_identifiers8"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

