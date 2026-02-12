
# Search Schedules Request

*This model accepts additional fields of type Any.*

## Structure

`SearchSchedulesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata` | [`List[MetadataInput]`](../../doc/models/metadata-input.md) | Optional | Metadata objects associated with the scheduled jobs. |
| `record_offset` | `int` | Optional | The starting record number from where the records should be included. |
| `record_size` | `int` | Optional | The number of records that should be included. |
| `sort_options` | [`SortingOptions`](../../doc/models/sorting-options.md) | Optional | Sort options. |
| `history_runs_options` | [`ScheduleHistoryRunsOptionsInput`](../../doc/models/schedule-history-runs-options-input.md) | Optional | Options while fetching history runs for the schedule. |
| `schedule_identifiers` | `List[str]` | Optional | unique ID or name of the Schedule |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata": [
    {
      "identifier": "identifier4",
      "type": "LIVEBOARD",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "record_offset": 96,
  "record_size": 104,
  "sort_options": {
    "field_name": "field_name6",
    "order": "order6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "history_runs_options": {
    "include_history_runs": false,
    "record_size": 198,
    "record_offset": 190,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

