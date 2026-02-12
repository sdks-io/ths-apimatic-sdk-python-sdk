
# Export Metadata Type Input

MetadataType InputType used in Export MetadataType API

*This model accepts additional fields of type Any.*

## Structure

`ExportMetadataTypeInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mtype` | [`Type17`](../../doc/models/type-17.md) | Optional | Type of metadata.<br><br>Required if the name of the object is set as the identifier. This attribute is optional when the object GUID is specified as the identifier. |
| `identifier` | `str` | Optional | Unique ID or name of the metadata object. Not required if the metadata type is ANSWER when session_id and generation_number is set. |
| `session_identifier` | `str` | Optional | Unique ID of the Answer session. Required if the metadata type is ANSWER and identifier is not set. |
| `generation_number` | `int` | Optional | Generation Number of the Answer session. Required if the metadata type is ANSWER and identifier is not set. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "CUSTOM_ACTION",
  "identifier": "identifier8",
  "session_identifier": "session_identifier4",
  "generation_number": 230,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

