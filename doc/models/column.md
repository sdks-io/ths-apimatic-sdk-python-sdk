
# Column

*This model accepts additional fields of type Any.*

## Structure

`Column`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Required | Name of the column |
| `data_type` | `str` | Required | Data type of the column |
| `is_aggregate` | `str` | Optional | Determines if the column schema is an aggregate |
| `can_import` | `bool` | Optional | Determines if the column schema can be imported |
| `selected` | `bool` | Optional | Determines if the table is selected |
| `is_linked_active` | `bool` | Optional | Determines if the table is linked |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name6",
  "data_type": "data_type4",
  "is_aggregate": "is_aggregate4",
  "can_import": false,
  "selected": false,
  "is_linked_active": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

