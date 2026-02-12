
# Agent Conversation

*This model accepts additional fields of type Any.*

## Structure

`AgentConversation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversation_id` | `str` | Required | Unique identifier of the conversation. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "conversation_id": "conversation_id8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

