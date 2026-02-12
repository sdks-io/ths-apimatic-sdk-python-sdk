
# Entity Header

*This model accepts additional fields of type Any.*

## Structure

`EntityHeader`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `description` | `str` | Optional | Description of the data source. |
| `data_source_name` | `str` | Optional | Display name of the data source. |
| `data_source_identifier` | `str` | Optional | Unique identifier of the data source. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "description": "description2",
  "data_source_name": "data_source_name8",
  "data_source_identifier": "data_source_identifier4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

