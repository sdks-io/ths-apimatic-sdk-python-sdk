
# External Table Input

*This model accepts additional fields of type Any.*

## Structure

`ExternalTableInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `connection_identifier` | `str` | Required | Unique ID or name of the connection. |
| `database_name` | `str` | Optional | Name of the database. |
| `schema_name` | `str` | Optional | Name of the schema. |
| `table_name` | `str` | Required | Name of the table. Table names may be case-sensitive depending on the database system. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "connection_identifier": "connection_identifier6",
  "database_name": "database_name2",
  "schema_name": "schema_name0",
  "table_name": "table_name8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

