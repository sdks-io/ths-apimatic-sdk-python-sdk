
# Response Schedule

*This model accepts additional fields of type Any.*

## Structure

`ResponseSchedule`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `author` | [`Author`](../../doc/models/author.md) | Required | Author of the schedule. |
| `creation_time_in_millis` | `Any` | Required | Schedule creation time in milliseconds. |
| `description` | `str` | Optional | Description of the job. |
| `file_format` | `str` | Required | Export file format. |
| `frequency` | [`Frequency`](../../doc/models/frequency.md) | Required | Configuration of schedule with cron expression |
| `id` | `str` | Required | GUID of the scheduled job. |
| `liveboard_options` | [`LiveboardOptions`](../../doc/models/liveboard-options.md) | Optional | Options to specify details of Liveboard. |
| `metadata` | [`MetadataResponse`](../../doc/models/metadata-response.md) | Required | - |
| `name` | `str` | Required | Name of the scheduled job. |
| `pdf_options` | [`PdfOptions`](../../doc/models/pdf-options.md) | Optional | Options for PDF export. |
| `recipient_details` | [`RecipientDetails`](../../doc/models/recipient-details.md) | Required | Recipient configuration which includes email address, ID or name of the users and groups. |
| `status` | `str` | Optional | Status of the job |
| `time_zone` | `str` | Required | Time zone |
| `history_runs` | [`List[ResponseScheduleRun]`](../../doc/models/response-schedule-run.md) | Optional | Schedule runs history records. |
| `personalised_view_id` | `str` | Optional | Personalised view id of the liveboard to be scheduled. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "author": {
    "id": "id0",
    "name": "name0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "creation_time_in_millis": {
    "key1": "val1",
    "key2": "val2"
  },
  "file_format": "file_format4",
  "frequency": {
    "cron_expression": {
      "day_of_month": "day_of_month2",
      "day_of_week": "day_of_week8",
      "hour": "hour2",
      "minute": "minute2",
      "month": "month2",
      "second": "second2",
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
  "id": "id8",
  "metadata": {
    "id": "id6",
    "type": "LIVEBOARD",
    "name": "name6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "name": "name8",
  "recipient_details": {
    "emails": [
      "emails3"
    ],
    "principals": [
      {
        "identifier": "identifier6",
        "type": "type4",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "identifier": "identifier6",
        "type": "type4",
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
  "time_zone": "time_zone0",
  "description": "description2",
  "liveboard_options": {
    "visualization_identifiers": [
      "visualization_identifiers2"
    ],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "pdf_options": {
    "complete_liveboard": false,
    "include_cover_page": false,
    "include_custom_logo": false,
    "include_filter_page": false,
    "include_page_number": false,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "status": "status0",
  "history_runs": [
    {
      "id": "id4",
      "start_time_in_millis": 242,
      "end_time_in_millis": 56,
      "status": "status4",
      "detail": "detail0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "id4",
      "start_time_in_millis": 242,
      "end_time_in_millis": 56,
      "status": "status4",
      "detail": "detail0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "id4",
      "start_time_in_millis": 242,
      "end_time_in_millis": 56,
      "status": "status4",
      "detail": "detail0",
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

