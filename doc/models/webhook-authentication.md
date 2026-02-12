
# Webhook Authentication

*This model accepts additional fields of type Any.*

## Structure

`WebhookAuthentication`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `api_key` | [`WebhookAuthApiKey`](../../doc/models/webhook-auth-api-key.md) | Optional | - |
| `basic_auth` | [`WebhookAuthBasicAuth`](../../doc/models/webhook-auth-basic-auth.md) | Optional | - |
| `bearer_token` | `str` | Optional | Redacted Bearer token authentication configuration. |
| `oauth_2` | [`WebhookAuthOauth2`](../../doc/models/webhook-auth-oauth-2.md) | Optional | - |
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
  "BEARER_TOKEN": "BEARER_TOKEN0",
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

