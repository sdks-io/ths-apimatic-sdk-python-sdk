
# Deploy Response

*This model accepts additional fields of type Any.*

## Structure

`DeployResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `file_name` | `str` | Optional | Name of the file deployed |
| `metadata_name` | `str` | Optional | Name of the metadata object |
| `metadata_type` | `str` | Optional | Type of the metadata object |
| `status_code` | `str` | Optional | Indicates the status of deployment for the file |
| `status_message` | `str` | Optional | Any error or warning with the deployment |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "file_name": "file_name0",
  "metadata_name": "metadata_name8",
  "metadata_type": "metadata_type6",
  "status_code": "status_code8",
  "status_message": "status_message0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

