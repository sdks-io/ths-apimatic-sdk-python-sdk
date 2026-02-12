
# Update Schedule Request

*This model accepts additional fields of type Any.*

## Structure

`UpdateScheduleRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Optional | Name of the scheduled job. |
| `description` | `str` | Optional | Description of the scheduled job. |
| `metadata_type` | [`MetadataType5`](../../doc/models/metadata-type-5.md) | Optional | Type of metadata object. |
| `metadata_identifier` | `str` | Optional | Unique ID or name of the metadata object. |
| `file_format` | [`FileFormat2`](../../doc/models/file-format-2.md) | Optional | Export file format. |
| `liveboard_options` | [`LiveboardOptionsInput`](../../doc/models/liveboard-options-input.md) | Optional | Options to specify the details of a Liveboard. |
| `pdf_options` | [`SchedulesPdfOptionsInput`](../../doc/models/schedules-pdf-options-input.md) | Optional | Options for PDF export. |
| `time_zone` | [`TimeZone`](../../doc/models/time-zone.md) | Optional | Time zone |
| `frequency` | [`FrequencyInput`](../../doc/models/frequency-input.md) | Optional | Frequency of the scheduled job run. |
| `recipient_details` | [`RecipientDetailsInput`](../../doc/models/recipient-details-input.md) | Optional | Recipients of the scheduled job notifications. You can add the ID or name of the ThoughtSpot users or groups as recipients in the `principals` array. If a recipient is not a ThoughtSpot user, specify email address. |
| `status` | [`Status4`](../../doc/models/status-4.md) | Optional | Status of the schedule |
| `personalised_view_id` | `str` | Optional | Personalised view id of the liveboard to be scheduled. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name0",
  "description": "description0",
  "metadata_type": "LIVEBOARD",
  "metadata_identifier": "metadata_identifier8",
  "file_format": "PDF",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

