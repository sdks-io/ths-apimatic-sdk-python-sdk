
# Copy Object Request

*This model accepts additional fields of type Any.*

## Structure

`CopyObjectRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `description` | `str` | Optional | Description of the new object |
| `identifier` | `str` | Required | GUID of metadata object to be copied (answer id or liveboard id) |
| `mtype` | [`Type32`](../../doc/models/type-32.md) | Optional | Type of metadata object |
| `title` | `str` | Optional | Title of the new object |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "description": "description0",
  "identifier": "identifier2",
  "type": "LIVEBOARD",
  "title": "title4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

