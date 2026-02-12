
# Webhook Search Response

*This model accepts additional fields of type Any.*

## Structure

`WebhookSearchResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `webhooks` | [`List[WebhookResponse]`](../../doc/models/webhook-response.md) | Required | List of webhook configurations matching the search criteria. |
| `pagination` | [`WebhookPagination`](../../doc/models/webhook-pagination.md) | Required | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "webhooks": [
    {
      "id": "id6",
      "name": "name6",
      "description": "description4",
      "org": {
        "id": "id6",
        "name": "name6",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "url": "url0",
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
      "creation_time_in_millis": 251.98,
      "modification_time_in_millis": 229.42,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "pagination": {
    "record_offset": 194,
    "record_size": 202,
    "total_count": 100,
    "has_more": false,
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

