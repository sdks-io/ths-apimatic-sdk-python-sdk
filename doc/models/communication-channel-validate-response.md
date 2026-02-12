
# Communication Channel Validate Response

Response containing validation results for communication channel configuration.

*This model accepts additional fields of type Any.*

## Structure

`CommunicationChannelValidateResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `channel_type` | `str` | Required, Constant | Type of communication channel that was validated.<br><br>**Value**: `"WEBHOOK"` |
| `channel_id` | `str` | Required | ID of the communication channel (e.g., webhook_id). |
| `channel_name` | `str` | Optional | Name of the communication channel (e.g., webhook name). |
| `event_type` | `str` | Required, Constant | Event type that was validated.<br><br>**Value**: `"LIVEBOARD_SCHEDULE"` |
| `job_id` | `str` | Required | Unique Job Id of the validation. |
| `result_code` | [`ResultCode`](../../doc/models/result-code.md) | Required | Overall result of the validation. |
| `details` | [`List[ChannelValidationDetail]`](../../doc/models/channel-validation-detail.md) | Optional | Detailed results of various validation sub-steps. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "channel_type": "WEBHOOK",
  "channel_id": "channel_id8",
  "event_type": "LIVEBOARD_SCHEDULE",
  "job_id": "job_id0",
  "result_code": "FAILED",
  "channel_name": "channel_name2",
  "details": [
    {
      "validation_step": "HTTP_CONNECTION_CHECK",
      "status": "SUCCESS",
      "http_status": 70,
      "error_message": "error_message2",
      "aws_s3_info": {
        "bucket_name": "bucket_name0",
        "file_name": "file_name2",
        "object_key": "object_key0",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "validation_step": "HTTP_CONNECTION_CHECK",
      "status": "SUCCESS",
      "http_status": 70,
      "error_message": "error_message2",
      "aws_s3_info": {
        "bucket_name": "bucket_name0",
        "file_name": "file_name2",
        "object_key": "object_key0",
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

