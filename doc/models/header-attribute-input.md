
# Header Attribute Input

Attribute to update in a header.

*This model accepts additional fields of type Any.*

## Structure

`HeaderAttributeInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Required | Attribute name to be updated. |
| `value` | `str` | Required | Attribute's new value. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name0",
  "value": "value2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

