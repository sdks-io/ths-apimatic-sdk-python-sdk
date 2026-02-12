
# Schema Object

*This model accepts additional fields of type Any.*

## Structure

`SchemaObject`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Required | Name of the schema. |
| `tables` | [`List[Table]`](../../doc/models/table.md) | Optional | Tables in the schema. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name6",
  "tables": [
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
        },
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

