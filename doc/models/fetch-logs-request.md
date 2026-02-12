
# Fetch Logs Request

*This model accepts additional fields of type Any.*

## Structure

`FetchLogsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `log_type` | `str` | Required, Constant | Name of the log type<br><br>**Value**: `"SECURITY_AUDIT"` |
| `start_epoch_time_in_millis` | `float` | Optional | Start time in EPOCH format |
| `end_epoch_time_in_millis` | `float` | Optional | End time in EPOCH format |
| `get_all_logs` | `bool` | Optional | Fetch all the logs. This is available from 9.10.5.cl<br><br>**Default**: `True` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "log_type": "SECURITY_AUDIT",
  "get_all_logs": true,
  "start_epoch_time_in_millis": 182.06,
  "end_epoch_time_in_millis": 16.82,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

