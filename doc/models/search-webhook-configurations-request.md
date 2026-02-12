
# Search Webhook Configurations Request

*This model accepts additional fields of type Any.*

## Structure

`SearchWebhookConfigurationsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `org_identifier` | `str` | Optional | Unique ID or name of the org. |
| `webhook_identifier` | `str` | Optional | Unique ID or name of the webhook. |
| `event_type` | [`EventType1`](../../doc/models/event-type-1.md) | Optional | Type of webhook event to filter by. |
| `record_offset` | `int` | Optional | The offset point, starting from where the webhooks should be included in the response.<br><br>**Default**: `0` |
| `record_size` | `int` | Optional | The number of webhooks that should be included in the response starting from offset position.<br><br>**Default**: `50` |
| `sort_options` | [`WebhookSortOptionsInput`](../../doc/models/webhook-sort-options-input.md) | Optional | Sort option includes sort field and sort order. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "record_offset": 0,
  "record_size": 50,
  "org_identifier": "org_identifier8",
  "webhook_identifier": "webhook_identifier0",
  "event_type": "LIVEBOARD_SCHEDULE",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

