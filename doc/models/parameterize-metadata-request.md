
# Parameterize Metadata Request

*This model accepts additional fields of type Any.*

## Structure

`ParameterizeMetadataRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata_type` | [`MetadataType3`](../../doc/models/metadata-type-3.md) | Optional | Type of metadata object to parameterize. |
| `metadata_identifier` | `str` | Required | Unique ID or name of the metadata object to parameterize. |
| `field_type` | [`FieldType`](../../doc/models/field-type.md) | Required | Type of field in the metadata to parameterize. |
| `field_name` | `str` | Required | Name of the field which needs to be parameterized. |
| `variable_identifier` | `str` | Required | Unique ID or name of the variable to use for parameterization |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_type": "CONNECTION_CONFIG",
  "metadata_identifier": "metadata_identifier2",
  "field_type": "ATTRIBUTE",
  "field_name": "field_name0",
  "variable_identifier": "variable_identifier6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

