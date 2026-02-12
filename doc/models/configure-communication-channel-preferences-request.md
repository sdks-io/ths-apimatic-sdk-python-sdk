
# Configure Communication Channel Preferences Request

*This model accepts additional fields of type Any.*

## Structure

`ConfigureCommunicationChannelPreferencesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cluster_preferences` | [`List[EventChannelConfigInput]`](../../doc/models/event-channel-config-input.md) | Optional | Cluster-level default configurations. |
| `org_preferences` | [`List[OrgChannelConfigInput]`](../../doc/models/org-channel-config-input.md) | Optional | Org-specific configurations. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "cluster_preferences": [
    {
      "event_type": "event_type8",
      "channels": [
        "WEBHOOK",
        "EMAIL"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "org_preferences": [
    {
      "org_identifier": "org_identifier0",
      "operation": "REPLACE",
      "preferences": [
        {
          "event_type": "event_type2",
          "channels": [
            "WEBHOOK",
            "EMAIL",
            "WEBHOOK"
          ],
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "event_type": "event_type2",
          "channels": [
            "WEBHOOK",
            "EMAIL",
            "WEBHOOK"
          ],
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "event_type": "event_type2",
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
      "reset_events": [
        "LIVEBOARD_SCHEDULE"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "org_identifier": "org_identifier0",
      "operation": "REPLACE",
      "preferences": [
        {
          "event_type": "event_type2",
          "channels": [
            "WEBHOOK",
            "EMAIL",
            "WEBHOOK"
          ],
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "event_type": "event_type2",
          "channels": [
            "WEBHOOK",
            "EMAIL",
            "WEBHOOK"
          ],
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "event_type": "event_type2",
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
      "reset_events": [
        "LIVEBOARD_SCHEDULE"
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

