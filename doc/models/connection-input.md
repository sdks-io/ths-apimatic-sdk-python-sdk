
# Connection Input

*This model accepts additional fields of type Any.*

## Structure

`ConnectionInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `identifier` | `str` | Optional | Unique ID or name of the connection. |
| `name_pattern` | `str` | Optional | A pattern to match case-insensitive name of the connection object. User `%` for a wildcard match. |
| `data_warehouse_objects` | [`List[DataWarehouseObjectInput]`](../../doc/models/data-warehouse-object-input.md) | Optional | Filter options for databases, schemas, tables and columns. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "identifier": "identifier0",
  "name_pattern": "name_pattern6",
  "data_warehouse_objects": [
    {
      "database": "database6",
      "schema": "schema6",
      "table": "table8",
      "column": "column0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "database": "database6",
      "schema": "schema6",
      "table": "table8",
      "column": "column0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "database": "database6",
      "schema": "schema6",
      "table": "table8",
      "column": "column0",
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

