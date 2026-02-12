
# Webhook Key Value Pair

Key-value pair for additional webhook headers.

*This model accepts additional fields of type Any.*

## Structure

`WebhookKeyValuePair`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `key` | `str` | Required | Header name. |
| `value` | `str` | Required | Header value. |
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

