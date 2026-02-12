
# Send Message Request

*This model accepts additional fields of type Any.*

## Structure

`SendMessageRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata_identifier` | `str` | Required | ID of the metadata object, such as a Worksheet or Model, to use as a data source for the conversation. |
| `message` | `str` | Required | A message string with the follow-up question to continue the conversation. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_identifier": "metadata_identifier4",
  "message": "message4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

