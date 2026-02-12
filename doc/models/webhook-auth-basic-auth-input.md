
# Webhook Auth Basic Auth Input

*This model accepts additional fields of type Any.*

## Structure

`WebhookAuthBasicAuthInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `username` | `str` | Required | Username for basic authentication. |
| `password` | `str` | Required | Password for basic authentication. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "username": "username4",
  "password": "password0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

