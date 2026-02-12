
# Event Channel Config

*This model accepts additional fields of type Any.*

## Structure

`EventChannelConfig`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `event_type` | `str` | Required, Constant | Type of event for which communication channels are configured<br><br>**Value**: `"LIVEBOARD_SCHEDULE"` |
| `channels` | [`List[Channel]`](../../doc/models/channel.md) | Required | Communication channels enabled for this event type. Empty array indicates no channels are enabled. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "event_type": "LIVEBOARD_SCHEDULE",
  "channels": [
    "WEBHOOK",
    "EMAIL",
    "WEBHOOK"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

