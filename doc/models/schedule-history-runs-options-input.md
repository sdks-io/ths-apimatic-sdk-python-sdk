
# Schedule History Runs Options Input

*This model accepts additional fields of type Any.*

## Structure

`ScheduleHistoryRunsOptionsInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `include_history_runs` | `bool` | Optional | Indicates whether to fetch history runs for the scheduled notification.<br><br>**Default**: `False` |
| `record_size` | `int` | Optional | Indicates the max number of records that can be fetched as past runs of any scheduled job.<br><br>**Default**: `10` |
| `record_offset` | `int` | Optional | Indicates the starting record number from where history runs records should be fetched.<br><br>**Default**: `0` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "include_history_runs": false,
  "record_size": 10,
  "record_offset": 0,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

