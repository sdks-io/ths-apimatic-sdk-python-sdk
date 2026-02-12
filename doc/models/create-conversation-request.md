
# Create Conversation Request

*This model accepts additional fields of type Any.*

## Structure

`CreateConversationRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata_identifier` | `str` | Required | ID of the metadata object, such as a Worksheet or Model, to use as a data source for the conversation. |
| `tokens` | `str` | Optional | Token string to set the context for the conversation. For example,`[sales],[item type],[state]`. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_identifier": "metadata_identifier8",
  "tokens": "tokens2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

