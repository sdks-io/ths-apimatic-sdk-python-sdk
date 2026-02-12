
# Log Response

*This model accepts additional fields of type Any.*

## Structure

`LogResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `date` | `str` | Required | Date timestamp of the log entry |
| `log` | `str` | Required | Log data |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "date": "date2",
  "log": "log4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

