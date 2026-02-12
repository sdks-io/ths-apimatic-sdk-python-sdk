
# Single Answer Request

*This model accepts additional fields of type Any.*

## Structure

`SingleAnswerRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `query` | `str` | Required | A natural language query string to generate the Answer. |
| `metadata_identifier` | `str` | Required | ID of the metadata object, such as a Worksheet or Model, to use as a data source for the query. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "query": "query0",
  "metadata_identifier": "metadata_identifier8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

