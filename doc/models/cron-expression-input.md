
# Cron Expression Input

Schedule selected cron expression.

*This model accepts additional fields of type Any.*

## Structure

`CronExpressionInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `day_of_month` | `str` | Required | Day of month of the object. |
| `day_of_week` | `str` | Required | Day of Week of the object. |
| `hour` | `str` | Required | Hour of the object. |
| `minute` | `str` | Required | Minute of the object. |
| `month` | `str` | Required | Month of the object. |
| `second` | `str` | Required | Second of the object. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "day_of_month": "day_of_month4",
  "day_of_week": "day_of_week6",
  "hour": "hour4",
  "minute": "minute4",
  "month": "month4",
  "second": "second0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

