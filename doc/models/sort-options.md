
# Sort Options

Sort options.

*This model accepts additional fields of type Any.*

## Structure

`SortOptions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `field_name` | [`FieldName`](../../doc/models/field-name.md) | Optional | Name of the field to apply the sort on. |
| `order` | [`Order`](../../doc/models/order.md) | Optional | Sort order : ASC(Ascending) or DESC(Descending). |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "field_name": "NAME",
  "order": "ASC",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

