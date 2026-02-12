
# Response Schedule Run

Schedule run response object

*This model accepts additional fields of type Any.*

## Structure

`ResponseScheduleRun`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | GUID of the scheduled job. |
| `start_time_in_millis` | `int` | Required | Schedule run start time in milliseconds. |
| `end_time_in_millis` | `int` | Required | Schedule run end time in milliseconds. |
| `status` | `str` | Required | Status of the schedule run. |
| `detail` | `str` | Optional | Message details related to the schedule run. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id8",
  "start_time_in_millis": 250,
  "end_time_in_millis": 64,
  "status": "status0",
  "detail": "detail4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

