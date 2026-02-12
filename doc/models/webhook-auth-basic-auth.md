
# Webhook Auth Basic Auth

*This model accepts additional fields of type Any.*

## Structure

`WebhookAuthBasicAuth`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `username` | `str` | Required | Username for basic authentication. |
| `password` | `str` | Required | Password for basic authentication. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "username": "username8",
  "password": "password6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

