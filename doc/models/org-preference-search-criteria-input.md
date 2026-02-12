
# Org Preference Search Criteria Input

*This model accepts additional fields of type Any.*

## Structure

`OrgPreferenceSearchCriteriaInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `org_identifier` | `str` | Required | Unique identifier or name of the org |
| `event_types` | [`List[EventType]`](../../doc/models/event-type.md) | Optional | Event types to search for. If not provided, all event types for this org are returned. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "org_identifier": "org_identifier4",
  "event_types": [
    "LIVEBOARD_SCHEDULE"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

