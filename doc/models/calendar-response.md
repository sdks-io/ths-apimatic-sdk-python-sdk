
# Calendar Response

*This model accepts additional fields of type Any.*

## Structure

`CalendarResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `calendar_name` | `str` | Optional | Name of the calendar |
| `connection_name` | `str` | Optional | Name of the connection |
| `data_warehouse_type` | `str` | Optional | Type of data warehouse |
| `modification_time_in_millis` | `str` | Optional | Last modification time in milliseconds |
| `author_name` | `str` | Optional | Name of the author who created the calendar |
| `connection_id` | `str` | Optional | Unique ID of the connection |
| `calendar_id` | `str` | Optional | Unique ID of the calendar |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "calendar_name": "calendar_name2",
  "connection_name": "connection_name4",
  "data_warehouse_type": "data_warehouse_type2",
  "modification_time_in_millis": "modification_time_in_millis4",
  "author_name": "author_name2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

