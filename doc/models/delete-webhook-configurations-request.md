
# Delete Webhook Configurations Request

*This model accepts additional fields of type Any.*

## Structure

`DeleteWebhookConfigurationsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `webhook_identifiers` | `List[str]` | Required | List of webhook identifiers to delete. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "webhook_identifiers": [
    "webhook_identifiers7",
    "webhook_identifiers8"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

