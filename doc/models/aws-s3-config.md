
# Aws S3 Config

AWS S3 storage configuration details.

*This model accepts additional fields of type Any.*

## Structure

`AwsS3Config`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bucket_name` | `str` | Required | Name of the S3 bucket where webhook payloads are stored. |
| `region` | `str` | Required | AWS region where the S3 bucket is located. |
| `role_arn` | `str` | Required | ARN of the IAM role used for S3 access. |
| `external_id` | `str` | Optional | External ID for secure cross-account role assumption. |
| `path_prefix` | `str` | Optional | Path prefix for organizing objects within the bucket. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "bucket_name": "bucket_name2",
  "region": "region4",
  "role_arn": "role_arn8",
  "external_id": "external_id4",
  "path_prefix": "path_prefix4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

