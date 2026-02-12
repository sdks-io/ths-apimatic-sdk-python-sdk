
# Commit File Type

*This model accepts additional fields of type Any.*

## Structure

`CommitFileType`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `file_name` | `str` | Required | Name of the file deployed |
| `status_code` | `str` | Required | Indicates the status of deployment for the file |
| `status_message` | `str` | Optional | Any error or warning with the deployment |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "file_name": "file_name2",
  "status_code": "status_code6",
  "status_message": "status_message2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

