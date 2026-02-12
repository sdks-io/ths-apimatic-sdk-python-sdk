
# Webhook Authentication Input

*This model accepts additional fields of type Any.*

## Structure

`WebhookAuthenticationInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `api_key` | [`WebhookAuthApiKeyInput`](../../doc/models/webhook-auth-api-key-input.md) | Optional | - |
| `basic_auth` | [`WebhookAuthBasicAuthInput`](../../doc/models/webhook-auth-basic-auth-input.md) | Optional | - |
| `bearer_token` | `str` | Optional | Bearer token authentication configuration. |
| `oauth_2` | [`WebhookAuthOauth2Input`](../../doc/models/webhook-auth-oauth-2-input.md) | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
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
}
```

