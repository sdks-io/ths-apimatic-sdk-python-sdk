
# Response Worksheet to Model Conversion

Name of the conversion process, which involves converting worksheets to models.

*This model accepts additional fields of type Any.*

## Structure

`ResponseWorksheetToModelConversion`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Required | - |
| `success_count` | `int` | Required | The number of worksheets successfully converted to models. |
| `failure_count` | `int` | Required | The number of worksheets that failed to convert. |
| `incomplete_count` | `int` | Required | The number of worksheets that were incomplete during the conversion process. |
| `post_upgrade_failed_count` | `int` | Required | The number of worksheets that failed after an upgrade during the conversion process. |
| `total_time_in_millis` | `int` | Required | The total time taken to complete the conversion process in milliseconds. |
| `successful_entities` | [`ResponseSuccessfulEntities`](../../doc/models/response-successful-entities.md) | Required | Wrapper for the successful entities, as they are inside a 'data' field in the response. |
| `failed_entities` | [`ResponseFailedEntities`](../../doc/models/response-failed-entities.md) | Required | Wrapper for the failed entities, as they are inside a 'data' field in the response. |
| `incomplete_entities` | [`ResponseIncompleteEntities`](../../doc/models/response-incomplete-entities.md) | Required | Wrapper for the incomplete entities, as they are inside a 'data' field in the response. |
| `post_upgrade_failed_entities` | [`ResponsePostUpgradeFailedEntities`](../../doc/models/response-post-upgrade-failed-entities.md) | Required | Wrapper for the post-upgrade failed entities, as they are inside a 'data' field in the response. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name2",
  "success_count": 114,
  "failure_count": 252,
  "incomplete_count": 124,
  "post_upgrade_failed_count": 16,
  "total_time_in_millis": 176,
  "successful_entities": {
    "data": [
      {
        "id": "id0",
        "name": "name0",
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
  },
  "failed_entities": {
    "data": [
      {
        "id": "id0",
        "name": "name0",
        "error": "error4",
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
  },
  "incomplete_entities": {
    "data": [
      {
        "id": "id0",
        "name": "name0",
        "error": "error4",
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
  },
  "post_upgrade_failed_entities": {
    "data": [
      {
        "id": "id0",
        "name": "name0",
        "error": "error4",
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
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

