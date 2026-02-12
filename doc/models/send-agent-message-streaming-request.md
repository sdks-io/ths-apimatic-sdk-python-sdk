
# Send Agent Message Streaming Request

*This model accepts additional fields of type Any.*

## Structure

`SendAgentMessageStreamingRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversation_identifier` | `str` | Required | Unique identifier for the conversation (used to track context) |
| `messages` | `List[str]` | Required | messages to be sent to the agent |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "conversation_identifier": "conversation_identifier0",
  "messages": [
    "messages0",
    "messages1"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

