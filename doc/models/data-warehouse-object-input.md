
# Data Warehouse Object Input

*This model accepts additional fields of type Any.*

## Structure

`DataWarehouseObjectInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `database` | `str` | Optional | Name of the database. |
| `schema` | `str` | Optional | Name of the schema within the database. |
| `table` | `str` | Optional | Name of the table within the schema. |
| `column` | `str` | Optional | Name of the column within the table. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "database": "database6",
  "schema": "schema8",
  "table": "table4",
  "column": "column2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

