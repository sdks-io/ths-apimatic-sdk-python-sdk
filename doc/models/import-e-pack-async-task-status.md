
# Import E Pack Async Task Status

*This model accepts additional fields of type Any.*

## Structure

`ImportEPackAsyncTaskStatus`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tenant_id` | `str` | Optional | GUID of tenant from which the task is initiated. |
| `org_id` | `int` | Optional | Organisation ID of the user who initiated the task. |
| `task_id` | `str` | Optional | Unique identifier for the task. |
| `task_name` | `str` | Optional | Name of the task. |
| `import_response` | `Any` | Optional | Response of imported objects so far. |
| `task_status` | [`TaskStatus`](../../doc/models/task-status.md) | Optional | Current status of the task. |
| `author_id` | `str` | Optional | ID of the user who initiated the task. |
| `import_policy` | [`ImportPolicy`](../../doc/models/import-policy.md) | Optional | Policy used for the import task. |
| `created_at` | `float` | Optional | Time when the task was created (in ms since epoch). |
| `in_progress_at` | `float` | Optional | Time when the task started (in ms since epoch). |
| `completed_at` | `float` | Optional | Time when the task was completed (in ms since epoch). |
| `total_object_count` | `int` | Optional | Total number of objects to process. |
| `object_processed_count` | `int` | Optional | Number of objects processed so far. |
| `modified_at` | `float` | Optional | Last time the task status was updated (in ms since epoch). |
| `author_display_name` | `str` | Optional | Display name of the user who initiated the task. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "tenant_id": "tenant_id6",
  "org_id": 236,
  "task_id": "task_id2",
  "task_name": "task_name6",
  "import_response": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

