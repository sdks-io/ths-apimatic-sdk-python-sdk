
# Webhook Key Value Pair Input

Key-value pair input for additional webhook headers.

*This model accepts additional fields of type Any.*

## Structure

`WebhookKeyValuePairInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `key` | `str` | Required | Header name. |
| `value` | `str` | Required | Header value. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "key": "key8",
  "value": "value0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

