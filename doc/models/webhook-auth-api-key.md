
# Webhook Auth Api Key

*This model accepts additional fields of type Any.*

## Structure

`WebhookAuthApiKey`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `key` | `str` | Required | The header or query parameter name for the API key. |
| `value` | `str` | Required | The API key value. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "key": "key6",
  "value": "value8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

