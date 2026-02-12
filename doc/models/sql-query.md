
# Sql Query

Response format associated with fetch SQL query api

*This model accepts additional fields of type Any.*

## Structure

`SqlQuery`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata_id` | `str` | Required | Unique identifier of the metadata. |
| `metadata_name` | `str` | Required | Name of the metadata. |
| `sql_query` | `str` | Required | SQL query of a metadata object. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_id": "metadata_id4",
  "metadata_name": "metadata_name4",
  "sql_query": "sql_query0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

