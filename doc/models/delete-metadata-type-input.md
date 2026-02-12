
# Delete Metadata Type Input

MetadataType InputType used in Delete MetadataType API

*This model accepts additional fields of type Any.*

## Structure

`DeleteMetadataTypeInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mtype` | [`Type18`](../../doc/models/type-18.md) | Optional | Type of metadata.<br><br>Required if the name of the object is set as the identifier. This attribute is optional when the object GUID is specified as the identifier. |
| `identifier` | `str` | Required | Unique ID or name of the metadata object. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "LOGICAL_COLUMN",
  "identifier": "identifier0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

