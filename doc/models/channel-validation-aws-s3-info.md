
# Channel Validation Aws S3 Info

AWS S3 storage information returned from a validation step.

*This model accepts additional fields of type Any.*

## Structure

`ChannelValidationAwsS3Info`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bucket_name` | `str` | Optional | Name of the S3 bucket. |
| `file_name` | `str` | Optional | Name of the uploaded file. |
| `object_key` | `str` | Optional | Key of the object in S3 storage. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "bucket_name": "bucket_name2",
  "file_name": "file_name0",
  "object_key": "object_key2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

