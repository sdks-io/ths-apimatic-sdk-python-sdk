
# Conversation

*This model accepts additional fields of type Any.*

## Structure

`Conversation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversation_identifier` | `str` | Required | Unique identifier of the conversation. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "conversation_identifier": "conversation_identifier8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

