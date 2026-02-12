
# Search Commits Request

*This model accepts additional fields of type Any.*

## Structure

`SearchCommitsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata_identifier` | `str` | Required | Unique ID or name of the metadata. |
| `metadata_type` | [`MetadataType7`](../../doc/models/metadata-type-7.md) | Optional | Type of metadata. |
| `branch_name` | `str` | Optional | Name of the branch from which commit history needs to be displayed.<br><br>Note: If no branch_name is specified, then commits will be returned for the default branch for this configuration. |
| `record_offset` | `int` | Optional | Record offset point in the commit history to display the response.<br><br>Note: If no record offset is specified, the beginning of the record will be considered. |
| `record_size` | `int` | Optional | Number of history records from record offset point to be displayed in the response.<br><br>Note: If no record size is specified, then all the records will be considered. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_identifier": "metadata_identifier2",
  "metadata_type": "LIVEBOARD",
  "branch_name": "branch_name8",
  "record_offset": 206,
  "record_size": 214,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

