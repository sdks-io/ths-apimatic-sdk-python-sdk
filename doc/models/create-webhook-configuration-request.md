
# Create Webhook Configuration Request

*This model accepts additional fields of type Any.*

## Structure

`CreateWebhookConfigurationRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Required | Name of the webhook configuration. |
| `description` | `str` | Optional | Description of the webhook configuration. |
| `url` | `str` | Required | The webhook endpoint URL. |
| `url_params` | `Any` | Optional | Additional URL parameters as key-value pairs. |
| `events` | [`List[Event]`](../../doc/models/event.md) | Required | List of events to subscribe to. |
| `authentication` | [`WebhookAuthenticationInput`](../../doc/models/webhook-authentication-input.md) | Optional | Authorization configuration for the webhook. |
| `signature_verification` | [`WebhookSignatureVerificationInput`](../../doc/models/webhook-signature-verification-input.md) | Optional | Configuration for webhook signature verification. |
| `storage_destination` | [`StorageDestinationInput`](../../doc/models/storage-destination-input.md) | Optional | Configuration for storage destination.<br>Example: {"storage_type": "AWS_S3", "storage_config": {"aws_s3_config": {"bucket_name": "my-webhook-files", "region": "us-west-2", "role_arn": "arn:aws:iam::123456789012:role/ThoughtSpotDeliveryRole", "external_id": "ts-webhook-a1b2c3d4-7890", "path_prefix": "thoughtspot-webhooks/"}}} <br/>  <span class="since-beta-tag">Version: 26.3.0.cl or later</span> |
| `additional_headers` | [`List[WebhookKeyValuePairInput]`](../../doc/models/webhook-key-value-pair-input.md) | Optional | Additional headers as an array of key-value pairs.<br>Example: [{"key": "X-Custom-Header", "value": "custom_value"}] <br/>  <span class="since-beta-tag">Version: 26.4.0.cl or later</span> |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name4",
  "description": "description4",
  "url": "url8",
  "url_params": {
    "key1": "val1",
    "key2": "val2"
  },
  "events": [
    "LIVEBOARD_SCHEDULE",
    "LIVEBOARD_SCHEDULE"
  ],
  "authentication": {
    "API_KEY": {
      "key": "key6",
      "value": "value8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "BASIC_AUTH": {
      "username": "username2",
      "password": "password2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "BEARER_TOKEN": "BEARER_TOKEN2",
    "OAUTH2": {
      "authorization_url": "authorization_url8",
      "client_id": "client_id0",
      "client_secret": "client_secret6",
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
  "signature_verification": {
    "type": "type6",
    "header": "header2",
    "algorithm": "algorithm8",
    "secret": "secret0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "storage_destination": {
    "storage_type": "storage_type0",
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
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

