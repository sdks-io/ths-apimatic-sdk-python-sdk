
# Generate Csv Request

*This model accepts additional fields of type Any.*

## Structure

`GenerateCsvRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `start_date` | `str` | Required | Start date for the calendar in `MM/dd/yyyy` format. |
| `end_date` | `str` | Required | End date for the calendar in `MM/dd/yyyy` format. |
| `calendar_type` | [`CalendarType`](../../doc/models/calendar-type.md) | Optional | Type of the calendar.<br><br>**Default**: `"MONTH_OFFSET"` |
| `month_offset` | [`MonthOffset1`](../../doc/models/month-offset-1.md) | Optional | Month offset to start calendar from `January`.<br><br>**Default**: `"January"` |
| `start_day_of_week` | [`StartDayOfWeek`](../../doc/models/start-day-of-week.md) | Optional | Specify the starting day of the week.<br><br>**Default**: `"Sunday"` |
| `quarter_name_prefix` | `str` | Optional | Prefix to add before the quarter. |
| `year_name_prefix` | `str` | Optional | Prefix to add before the year. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "start_date": "start_date4",
  "end_date": "end_date0",
  "calendar_type": "MONTH_OFFSET",
  "month_offset": "January",
  "start_day_of_week": "Sunday",
  "quarter_name_prefix": "quarter_name_prefix4",
  "year_name_prefix": "year_name_prefix0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

