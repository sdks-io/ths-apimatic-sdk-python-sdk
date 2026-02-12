
# Validate Communication Channel Request

*This model accepts additional fields of type Any.*

## Structure

`ValidateCommunicationChannelRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `channel_type` | `str` | Required, Constant | Type of communication channel to validate (e.g., WEBHOOK).<br><br>**Value**: `"WEBHOOK"` |
| `channel_identifier` | `str` | Required | Unique identifier or name for the communication channel. |
| `event_type` | `str` | Required, Constant | Event type to validate for this channel.<br><br>**Value**: `"LIVEBOARD_SCHEDULE"` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "channel_type": "WEBHOOK",
  "channel_identifier": "channel_identifier6",
  "event_type": "LIVEBOARD_SCHEDULE",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

