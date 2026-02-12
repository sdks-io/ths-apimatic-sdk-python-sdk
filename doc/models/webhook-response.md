
# Webhook Response

*This model accepts additional fields of type Any.*

## Structure

`WebhookResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | Unique identifier of the webhook configuration. |
| `name` | `str` | Required | Name of the webhook configuration. |
| `description` | `str` | Optional | Description of the webhook configuration. |
| `org` | [`WebhookOrg`](../../doc/models/webhook-org.md) | Optional | - |
| `url` | `str` | Required | The webhook endpoint URL. |
| `url_params` | `Any` | Optional | Additional URL parameters as key-value pairs. |
| `events` | [`List[Event]`](../../doc/models/event.md) | Required | List of events this webhook subscribes to. |
| `authentication` | [`WebhookAuthentication`](../../doc/models/webhook-authentication.md) | Optional | - |
| `signature_verification` | [`WebhookSignatureVerification`](../../doc/models/webhook-signature-verification.md) | Optional | - |
| `additional_headers` | [`List[WebhookKeyValuePair]`](../../doc/models/webhook-key-value-pair.md) | Optional | Additional headers as an array of key-value pairs. <br/>  <span class="since-beta-tag">Version: 26.4.0.cl or later</span> |
| `creation_time_in_millis` | `float` | Required | Creation time of the webhook configuration in milliseconds. |
| `modification_time_in_millis` | `float` | Required | Last modified time of the webhook configuration in milliseconds. |
| `created_by` | [`WebhookUser`](../../doc/models/webhook-user.md) | Optional | - |
| `last_modified_by` | [`WebhookUser`](../../doc/models/webhook-user.md) | Optional | - |
| `storage_destination` | [`StorageDestination`](../../doc/models/storage-destination.md) | Optional | Storage destination configuration for webhook payload delivery. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id2",
  "name": "name2",
  "description": "description2",
  "org": {
    "id": "id6",
    "name": "name6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "url": "url6",
  "url_params": {
    "key1": "val1",
    "key2": "val2"
  },
  "events": [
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
  "creation_time_in_millis": 243.82,
  "modification_time_in_millis": 237.58,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

