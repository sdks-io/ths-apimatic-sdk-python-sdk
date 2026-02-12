
# Sort Option

*This model accepts additional fields of type Any.*

## Structure

`SortOption`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `field_name` | [`FieldName3`](../../doc/models/field-name-3.md) | Optional | Name of the field to apply the sort on.<br><br>**Default**: `"DEFAULT"` |
| `order` | [`Order`](../../doc/models/order.md) | Optional | Sort order : ASC(Ascending) or DESC(Descending).<br><br>**Default**: `"ASC"` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "field_name": "DEFAULT",
  "order": "ASC",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

