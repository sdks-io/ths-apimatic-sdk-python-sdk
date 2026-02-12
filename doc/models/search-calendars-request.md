
# Search Calendars Request

*This model accepts additional fields of type Any.*

## Structure

`SearchCalendarsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `connection_identifier` | `str` | Optional | Unique ID or name of the connection. |
| `name_pattern` | `str` | Optional | Pattern to match for calendar names (use '%' for wildcard match). |
| `record_offset` | `int` | Optional | The starting record number from where the records should be included.<br><br>**Default**: `0` |
| `record_size` | `int` | Optional | The number of records that should be included.<br><br>**Default**: `10` |
| `sort_options` | [`SortOption`](../../doc/models/sort-option.md) | Optional | Sort options. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "record_offset": 0,
  "record_size": 10,
  "connection_identifier": "connection_identifier0",
  "name_pattern": "name_pattern8",
  "sort_options": {
    "field_name": "DEFAULT",
    "order": "ASC",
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

