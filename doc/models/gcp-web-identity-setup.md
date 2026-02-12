
# Gcp Web Identity Setup

Setup information for GCP clusters using STS AssumeRoleWithWebIdentity.
ThoughtSpot will use its GCP service account to obtain OIDC tokens for AWS access.
Example:
{
"thoughtspot_gcp_service_account_id": "115663769112811637952",
"oidc_provider": "accounts.google.com",
"trust_policy_template": {
"Version": "2012-10-17",
"Statement": [{
"Effect": "Allow",
"Principal": { "Federated": "arn:aws:iam::YOUR_AWS_ACCOUNT_ID:oidc-provider/accounts.google.com" },
"Action": "sts:AssumeRoleWithWebIdentity",
"Condition": { "StringEquals": { "accounts.google.com:sub": "115663769112811637952" } }
}]
},
"setup_instructions": [
"1. Add accounts.google.com as an Identity Provider in AWS IAM",
"2. Create an IAM role with Web Identity Federation trust",
"3. Configure the trust policy with ThoughtSpot's GCP service account ID",
"4. Attach S3 permissions (s3:PutObject, s3:PutObjectAcl) to the role",
"5. Use the role ARN in your webhook storage configuration"
]
}

*This model accepts additional fields of type Any.*

## Structure

`GcpWebIdentitySetup`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `thoughtspot_gcp_service_account_id` | `str` | Required | ThoughtSpot's GCP service account unique ID (numeric).<br>This is the 'sub' claim in OIDC tokens and must be included in your<br>IAM role's trust policy condition.<br>Example: "115663769112811637952" |
| `oidc_provider` | `str` | Optional | The OIDC identity provider URL. For GCP, this is always 'accounts.google.com'.<br>You must configure this as an Identity Provider in AWS IAM.<br>Example: "accounts.google.com" |
| `trust_policy_template` | `Any` | Required | Sample IAM trust policy JSON object for Web Identity Federation.<br>This policy allows ThoughtSpot's GCP service account to assume your AWS role.<br>Example: { "Version": "2012-10-17", "Statement": [{ "Effect": "Allow", "Principal": { "Federated": "arn:aws:iam::YOUR_AWS_ACCOUNT_ID:oidc-provider/accounts.google.com" }, "Action": "sts:AssumeRoleWithWebIdentity", "Condition": { "StringEquals": { "accounts.google.com:sub": "115663769112811637952" } } }] } |
| `setup_instructions` | `List[str]` | Optional | Step-by-step instructions to configure AWS for GCP Web Identity Federation.<br>Example: ["1. Add accounts.google.com as an Identity Provider in AWS IAM", "2. Create an IAM role with Web Identity Federation trust"] |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "thoughtspot_gcp_service_account_id": "thoughtspot_gcp_service_account_id4",
  "oidc_provider": "oidc_provider4",
  "trust_policy_template": {
    "key1": "val1",
    "key2": "val2"
  },
  "setup_instructions": [
    "setup_instructions2",
    "setup_instructions1",
    "setup_instructions0"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

