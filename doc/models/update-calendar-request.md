
# Update Calendar Request

*This model accepts additional fields of type Any.*

## Structure

`UpdateCalendarRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `update_method` | [`UpdateMethod`](../../doc/models/update-method.md) | Optional | Type of update operation.<br><br>**Default**: `"FROM_INPUT_PARAMS"` |
| `table_reference` | [`ExternalTableInput`](../../doc/models/external-table-input.md) | Required | Table reference containing connection identifier and table details in this format: `{"connection_identifier":"conn1", "database_name":"db1", "schema_name":"sc1", "table_name":"tb1"}`. |
| `start_date` | `str` | Optional | Start date for the calendar in `MM/dd/yyyy` format. This parameter is mandatory if `update_method` is set as `FROM_INPUT_PARAMS`. |
| `end_date` | `str` | Optional | End date for the calendar in `MM/dd/yyyy` format. This parameter is mandatory if `update_method` is set as `FROM_INPUT_PARAMS`. |
| `calendar_type` | [`CalendarType`](../../doc/models/calendar-type.md) | Optional | Type of the calendar.<br><br>**Default**: `"MONTH_OFFSET"` |
| `month_offset` | [`MonthOffset`](../../doc/models/month-offset.md) | Optional | Specify the month in which the fiscal or custom calendar year should start. For example, if you set `month_offset` to "April", the custom calendar will treat "April" as the first month of the year, and the related attributes such as quarters and start date will be based on this offset. The default value is `January`, which represents the standard calendar year (January to December).<br><br>**Default**: `"January"` |
| `start_day_of_week` | [`StartDayOfWeek2`](../../doc/models/start-day-of-week-2.md) | Optional | Specify the starting day of the week<br><br>**Default**: `"Sunday"` |
| `quarter_name_prefix` | `str` | Optional | Prefix to add before the quarter. |
| `year_name_prefix` | `str` | Optional | Prefix to add before the year. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "update_method": "FROM_INPUT_PARAMS",
  "table_reference": {
    "connection_identifier": "connection_identifier4",
    "database_name": "database_name0",
    "schema_name": "schema_name8",
    "table_name": "table_name6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "calendar_type": "MONTH_OFFSET",
  "month_offset": "January",
  "start_day_of_week": "Sunday",
  "start_date": "start_date4",
  "end_date": "end_date0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

