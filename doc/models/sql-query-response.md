
# Sql Query Response

*This model accepts additional fields of type Any.*

## Structure

`SqlQueryResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata_id` | `str` | Required | Unique identifier of the metadata. |
| `metadata_name` | `str` | Required | Name of the metadata. |
| `metadata_type` | [`MetadataType1`](../../doc/models/metadata-type-1.md) | Required | Type of the metadata. |
| `sql_queries` | [`List[SqlQuery]`](../../doc/models/sql-query.md) | Required | SQL query details of metadata objects. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_id": "metadata_id2",
  "metadata_name": "metadata_name2",
  "metadata_type": "ANSWER",
  "sql_queries": [
    {
      "metadata_id": "metadata_id2",
      "metadata_name": "metadata_name2",
      "sql_query": "sql_query2",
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

