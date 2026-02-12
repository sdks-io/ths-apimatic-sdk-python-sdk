
# Storage Destination Input

Input type for storage destination configuration.

*This model accepts additional fields of type Any.*

## Structure

`StorageDestinationInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `storage_type` | `str` | Required, Constant | Type of storage destination.<br>Example: "AWS_S3"<br><br>**Value**: `"AWS_S3"` |
| `storage_config` | [`StorageConfigInput`](../../doc/models/storage-config-input.md) | Required | Input type for storage configuration. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "storage_type": "AWS_S3",
  "storage_config": {
    "aws_s3_config": {
      "bucket_name": "bucket_name4",
      "region": "region6",
      "role_arn": "role_arn6",
      "external_id": "external_id6",
      "path_prefix": "path_prefix6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

