
# Storage Config

Storage configuration containing provider-specific settings.

*This model accepts additional fields of type Any.*

## Structure

`StorageConfig`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `aws_s_3_config` | [`AwsS3Config`](../../doc/models/aws-s3-config.md) | Optional | AWS S3 storage configuration details. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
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
}
```

