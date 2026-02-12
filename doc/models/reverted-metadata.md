
# Reverted Metadata

*This model accepts additional fields of type Any.*

## Structure

`RevertedMetadata`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `file_name` | `str` | Required | Name of the file deployed |
| `metadata_name` | `str` | Required | Name of the metadata object |
| `metadata_type` | `str` | Required | Type of the metadata object |
| `status_code` | `str` | Required | Indicates the status of deployment for the file |
| `status_message` | `str` | Required | Any error or warning with the deployment |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "file_name": "file_name6",
  "metadata_name": "metadata_name2",
  "metadata_type": "metadata_type0",
  "status_code": "status_code2",
  "status_message": "status_message6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

