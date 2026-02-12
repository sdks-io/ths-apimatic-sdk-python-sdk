
# Org Channel Config Response

*This model accepts additional fields of type Any.*

## Structure

`OrgChannelConfigResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `org` | [`OrgDetails`](../../doc/models/org-details.md) | Required | - |
| `preferences` | [`List[EventChannelConfig]`](../../doc/models/event-channel-config.md) | Required | Event-specific communication channel configurations for this org |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "org": {
    "id": "id6",
    "name": "name6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "preferences": [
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

