
# Aws Assume Role Setup

Setup information for AWS clusters using STS AssumeRole.
ThoughtSpot will use its AWS IAM role to assume your role in your AWS account.
Example:
{
"thoughtspot_aws_account_id": "123456789012",
"trust_policy_template": {
"Version": "2012-10-17",
"Statement": [{
"Effect": "Allow",
"Principal": { "AWS": "arn:aws:iam::123456789012:root" },
"Action": "sts:AssumeRole",
"Condition": { "StringEquals": { "sts:ExternalId": "your-external-id" } }
}]
},
"setup_instructions": [
"1. Create an IAM role in your AWS account",
"2. Copy the trust policy template and attach it to your role",
"3. Attach S3 permissions (s3:PutObject, s3:PutObjectAcl) to the role",
"4. Use the role ARN in your webhook storage configuration"
]
}

*This model accepts additional fields of type Any.*

## Structure

`AwsAssumeRoleSetup`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `thoughtspot_aws_account_id` | `str` | Required | ThoughtSpot's AWS Account ID. You must include this in your IAM role's<br>trust policy to allow ThoughtSpot to assume your role.<br>Example: "123456789012" |
| `trust_policy_template` | `Any` | Required | Sample IAM trust policy JSON object that you should attach to your IAM role.<br>The policy includes ThoughtSpot's AWS Account ID and your External ID.<br>Example: { "Version": "2012-10-17", "Statement": [{ "Effect": "Allow", "Principal": { "AWS": "arn:aws:iam::123456789012:root" }, "Action": "sts:AssumeRole", "Condition": { "StringEquals": { "sts:ExternalId": "your-external-id" } } }] } |
| `setup_instructions` | `List[str]` | Optional | Step-by-step instructions to configure your AWS IAM role.<br>Example: ["1. Create an IAM role in your AWS account", "2. Add the trust policy with ThoughtSpot's AWS Account ID"] |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "thoughtspot_aws_account_id": "thoughtspot_aws_account_id4",
  "trust_policy_template": {
    "key1": "val1",
    "key2": "val2"
  },
  "setup_instructions": [
    "setup_instructions0",
    "setup_instructions9"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

