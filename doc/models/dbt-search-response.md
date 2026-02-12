
# Dbt Search Response

*This model accepts additional fields of type Any.*

## Structure

`DbtSearchResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `dbt_connection_identifier` | `str` | Optional | - |
| `project_name` | `str` | Optional | - |
| `connection_id` | `str` | Optional | - |
| `connection_name` | `str` | Optional | - |
| `cdw_database` | `str` | Optional | - |
| `import_type` | `str` | Optional | - |
| `author_name` | `str` | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "dbt_connection_identifier": "dbt_connection_identifier2",
  "project_name": "project_name4",
  "connection_id": "connection_id6",
  "connection_name": "connection_name2",
  "cdw_database": "cdw_database8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

