
# Fetch Answer Sql Query Request

*This model accepts additional fields of type Any.*

## Structure

`FetchAnswerSqlQueryRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata_identifier` | `str` | Required | ID or name of an Answer. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_identifier": "metadata_identifier0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

