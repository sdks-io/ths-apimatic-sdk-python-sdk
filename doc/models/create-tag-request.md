
# Create Tag Request

*This model accepts additional fields of type Any.*

## Structure

`CreateTagRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Required | Name of the tag. |
| `color` | `str` | Optional | Hex color code to be assigned to the tag. For example, #ff78a9. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name4",
  "color": "color2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

