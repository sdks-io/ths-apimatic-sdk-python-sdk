
# Sorting Options

Sort options.

*This model accepts additional fields of type Any.*

## Structure

`SortingOptions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `field_name` | `str` | Optional | Name of the field to apply the sort on. |
| `order` | `str` | Optional | Sort order : ASC(Ascending) or DESC(Descending). |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "field_name": "field_name8",
  "order": "order8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

