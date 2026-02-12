
# Fetch Async Import Task Status Request

*This model accepts additional fields of type Any.*

## Structure

`FetchAsyncImportTaskStatusRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `task_ids` | `List[str]` | Optional | List of task IDs to fetch status for. |
| `task_status` | [`List[TaskStatus1]`](../../doc/models/task-status-1.md) | Optional | List of task statuses to filter on. Valid values: [IN_QUEUE, IN_PROGRESS, COMPLETED, FAILED] |
| `author_identifier` | `str` | Optional | Author GUID or name of async import tasks to filter on. |
| `record_offset` | `int` | Optional | The offset point, starting from where the task status should be included in the response.<br><br>**Default**: `0` |
| `record_size` | `int` | Optional | The number of task statuses that should be included in the response starting from offset position.<br><br>**Default**: `5` |
| `include_import_response` | `bool` | Optional | Boolean flag to specify whether to include import response in the task status objects.<br><br>**Default**: `False` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "record_offset": 0,
  "record_size": 5,
  "include_import_response": false,
  "task_ids": [
    "task_ids8",
    "task_ids9"
  ],
  "task_status": [
    "IN_QUEUE",
    "IN_PROGRESS"
  ],
  "author_identifier": "author_identifier6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

