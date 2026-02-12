
# Webhook Auth Oauth 2 Input

*This model accepts additional fields of type Any.*

## Structure

`WebhookAuthOauth2Input`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization_url` | `str` | Required | OAuth2 authorization server URL. |
| `client_id` | `str` | Required | OAuth2 client identifier. |
| `client_secret` | `str` | Required | OAuth2 client secret key. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "authorization_url": "authorization_url0",
  "client_id": "client_id2",
  "client_secret": "client_secret8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

