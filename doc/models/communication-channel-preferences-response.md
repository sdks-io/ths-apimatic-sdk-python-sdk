
# Communication Channel Preferences Response

*This model accepts additional fields of type Any.*

## Structure

`CommunicationChannelPreferencesResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cluster_preferences` | [`List[EventChannelConfig]`](../../doc/models/event-channel-config.md) | Optional | Cluster-level default configurations. |
| `org_preferences` | [`List[OrgChannelConfigResponse]`](../../doc/models/org-channel-config-response.md) | Optional | Org-specific configurations. |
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
    },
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
    },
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

