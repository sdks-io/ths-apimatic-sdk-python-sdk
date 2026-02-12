
# Webhook Delete Response

*This model accepts additional fields of type Any.*

## Structure

`WebhookDeleteResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `deleted_count` | `int` | Required | Number of webhooks successfully deleted. |
| `failed_count` | `int` | Required | Number of webhooks that failed to delete. |
| `deleted_webhooks` | [`List[WebhookResponse]`](../../doc/models/webhook-response.md) | Required | List of successfully deleted webhooks. |
| `failed_webhooks` | [`List[WebhookDeleteFailure]`](../../doc/models/webhook-delete-failure.md) | Required | List of webhooks that failed to delete with error details. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "deleted_count": 4,
  "failed_count": 44,
  "deleted_webhooks": [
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
      "creation_time_in_millis": 70.62,
      "modification_time_in_millis": 154.78,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "failed_webhooks": [
    {
      "id": "id2",
      "name": "name2",
      "error": "error6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

