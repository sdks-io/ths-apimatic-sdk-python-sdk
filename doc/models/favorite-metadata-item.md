
# Favorite Metadata Item

*This model accepts additional fields of type Any.*

## Structure

`FavoriteMetadataItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | Unique ID of the metadata object. |
| `name` | `str` | Required | name of the metadata object. |
| `mtype` | [`Type`](../../doc/models/type.md) | Required | Type of metadata object.<br><br>Required if the name of the object is set as the identifier. This attribute is optional when the object GUID is specified as the identifier. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id6",
  "name": "name6",
  "type": "LOGICAL_COLUMN",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

