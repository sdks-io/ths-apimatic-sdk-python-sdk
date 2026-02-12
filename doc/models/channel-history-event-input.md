
# Channel History Event Input

Event specification for channel history search.

*This model accepts additional fields of type Any.*

## Structure

`ChannelHistoryEventInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mtype` | `str` | Required, Constant | Type of the event.<br><br>**Value**: `"LIVEBOARD_SCHEDULE"` |
| `identifier` | `str` | Optional | Unique ID or name of the event. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "LIVEBOARD_SCHEDULE",
  "identifier": "identifier2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

