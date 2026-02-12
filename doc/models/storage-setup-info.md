
# Storage Setup Info

Setup information for customer-managed storage configuration.
Provides ThoughtSpot's identity information and IAM policy configuration
required for customers to set up cross-account access to their S3 buckets.
The response contains cluster-specific configuration based on the cluster_type:

- For AWS clusters: aws_config will be populated
- For GCP clusters: gcp_config will be populated
  Example query:

```graphql
query {
  getWebhookStorageConfig(webhook_identifier: "my-webhook") {
    cluster_type
    storage_type
    aws_config {
      thoughtspot_aws_account_id
      trust_policy_template
      setup_instructions
    }
    gcp_config {
      thoughtspot_gcp_service_account_id
      oidc_provider
      trust_policy_template
      setup_instructions
    }
  }
}
```

Example AWS response:
{
"cluster_type": "AWS",
"storage_type": "AWS_S3",
"aws_config": {
"thoughtspot_aws_account_id": "123456789012",
"trust_policy_template": { "Version": "2012-10-17", "Statement": [...] },
"setup_instructions": ["1. Create an IAM role...", "2. Add trust policy..."]
},
"gcp_config": null
}
Example GCP response:
{
"cluster_type": "GCP",
"storage_type": "AWS_S3",
"aws_config": null,
"gcp_config": {
"thoughtspot_gcp_service_account_id": "115663769112811637952",
"oidc_provider": "accounts.google.com",
"trust_policy_template": { "Version": "2012-10-17", "Statement": [...] },
"setup_instructions": ["1. Add accounts.google.com as Identity Provider..."]
}
}

*This model accepts additional fields of type Any.*

## Structure

`StorageSetupInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cluster_type` | [`ClusterType`](../../doc/models/cluster-type.md) | Required | The type of ThoughtSpot cluster deployment.<br>Determines which authentication method is used for S3 access.<br>Example: "AWS" or "GCP" |
| `storage_type` | `str` | Required, Constant | Type of storage destination (e.g., AWS_S3).<br><br>**Value**: `"AWS_S3"` |
| `aws_config` | [`AwsAssumeRoleSetup`](../../doc/models/aws-assume-role-setup.md) | Optional | Setup information for AWS clusters using STS AssumeRole.<br>ThoughtSpot will use its AWS IAM role to assume your role in your AWS account.<br>Example:<br>{<br>"thoughtspot_aws_account_id": "123456789012",<br>"trust_policy_template": {<br>"Version": "2012-10-17",<br>"Statement": [{<br>"Effect": "Allow",<br>"Principal": { "AWS": "arn:aws:iam::123456789012:root" },<br>"Action": "sts:AssumeRole",<br>"Condition": { "StringEquals": { "sts:ExternalId": "your-external-id" } }<br>}]<br>},<br>"setup_instructions": [<br>"1. Create an IAM role in your AWS account",<br>"2. Copy the trust policy template and attach it to your role",<br>"3. Attach S3 permissions (s3:PutObject, s3:PutObjectAcl) to the role",<br>"4. Use the role ARN in your webhook storage configuration"<br>]<br>} |
| `gcp_config` | [`GcpWebIdentitySetup`](../../doc/models/gcp-web-identity-setup.md) | Optional | Setup information for GCP clusters using STS AssumeRoleWithWebIdentity.<br>ThoughtSpot will use its GCP service account to obtain OIDC tokens for AWS access.<br>Example:<br>{<br>"thoughtspot_gcp_service_account_id": "115663769112811637952",<br>"oidc_provider": "accounts.google.com",<br>"trust_policy_template": {<br>"Version": "2012-10-17",<br>"Statement": [{<br>"Effect": "Allow",<br>"Principal": { "Federated": "arn:aws:iam::YOUR_AWS_ACCOUNT_ID:oidc-provider/accounts.google.com" },<br>"Action": "sts:AssumeRoleWithWebIdentity",<br>"Condition": { "StringEquals": { "accounts.google.com:sub": "115663769112811637952" } }<br>}]<br>},<br>"setup_instructions": [<br>"1. Add accounts.google.com as an Identity Provider in AWS IAM",<br>"2. Create an IAM role with Web Identity Federation trust",<br>"3. Configure the trust policy with ThoughtSpot's GCP service account ID",<br>"4. Attach S3 permissions (s3:PutObject, s3:PutObjectAcl) to the role",<br>"5. Use the role ARN in your webhook storage configuration"<br>]<br>} |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "cluster_type": "AWS",
  "storage_type": "AWS_S3",
  "aws_config": {
    "thoughtspot_aws_account_id": "thoughtspot_aws_account_id2",
    "trust_policy_template": {
      "key1": "val1",
      "key2": "val2"
    },
    "setup_instructions": [
      "setup_instructions8",
      "setup_instructions7",
      "setup_instructions6"
    ],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "gcp_config": {
    "thoughtspot_gcp_service_account_id": "thoughtspot_gcp_service_account_id0",
    "oidc_provider": "oidc_provider0",
    "trust_policy_template": {
      "key1": "val1",
      "key2": "val2"
    },
    "setup_instructions": [
      "setup_instructions8",
      "setup_instructions7",
      "setup_instructions6"
    ],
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

