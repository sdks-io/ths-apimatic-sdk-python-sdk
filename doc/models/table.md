
# Table

*This model accepts additional fields of type Any.*

## Structure

`Table`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Required | Name of the table. |
| `columns` | [`List[Column]`](../../doc/models/column.md) | Optional | Columns of the table. |
| `mtype` | `str` | Optional | Type of table. Either view or table |
| `description` | `str` | Optional | Description of the table |
| `selected` | `bool` | Optional | Determines if the table is selected |
| `linked` | `bool` | Optional | Determines if the table is linked |
| `relationships` | `List[Any]` | Optional | List of relationships for the table |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name8",
  "columns": [
    {
      "name": "name0",
      "data_type": "data_type8",
      "is_aggregate": "is_aggregate8",
      "can_import": false,
      "selected": false,
      "is_linked_active": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "type": "type2",
  "description": "description8",
  "selected": false,
  "linked": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

