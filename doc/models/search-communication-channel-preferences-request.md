
# Search Communication Channel Preferences Request

*This model accepts additional fields of type Any.*

## Structure

`SearchCommunicationChannelPreferencesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cluster_preferences` | [`List[ClusterPreference]`](../../doc/models/cluster-preference.md) | Optional | Event types to search for in cluster-level preferences. |
| `org_preferences` | [`List[OrgPreferenceSearchCriteriaInput]`](../../doc/models/org-preference-search-criteria-input.md) | Optional | Org-specific search criteria. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "cluster_preferences": [
    "LIVEBOARD_SCHEDULE",
    "LIVEBOARD_SCHEDULE",
    "LIVEBOARD_SCHEDULE"
  ],
  "org_preferences": [
    {
      "org_identifier": "org_identifier0",
      "event_types": [
        "LIVEBOARD_SCHEDULE",
        "LIVEBOARD_SCHEDULE",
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

