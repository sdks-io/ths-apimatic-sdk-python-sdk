
# Favorite Metadata Input

*This model accepts additional fields of type Any.*

## Structure

`FavoriteMetadataInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `identifier` | `str` | Optional | Unique ID or name of the metadata object. |
| `mtype` | [`Type1`](../../doc/models/type-1.md) | Optional | Type of metadata object.<br><br>Required if the name of the object is set as the identifier. This attribute is optional when the object GUID is specified as the identifier. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "identifier": "identifier2",
  "type": "LIVEBOARD",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

