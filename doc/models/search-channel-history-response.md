
# Search Channel History Response

Response wrapper for channel delivery history.

*This model accepts additional fields of type Any.*

## Structure

`SearchChannelHistoryResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `jobs` | [`List[ChannelHistoryJob]`](../../doc/models/channel-history-job.md) | Required | List of job execution records. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "jobs": [
    {
      "id": "id4",
      "status": "SUCCESS",
      "creation_time_in_millis": {
        "key1": "val1",
        "key2": "val2"
      },
      "detail": "detail0",
      "try_count": 204,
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

