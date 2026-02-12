
# Permissions Metadata Type Input

MetadataType InputType used in Permission API's

*This model accepts additional fields of type Any.*

## Structure

`PermissionsMetadataTypeInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mtype` | [`Type7`](../../doc/models/type-7.md) | Optional | Type of metadata object.<br><br>Required if the name of the object is set as the identifier. This attribute is optional when the object GUID is specified as the identifier. |
| `identifier` | `str` | Required | Unique ID or name of the metadata object. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "LIVEBOARD",
  "identifier": "identifier8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

