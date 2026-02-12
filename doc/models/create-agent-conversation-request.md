
# Create Agent Conversation Request

*This model accepts additional fields of type Any.*

## Structure

`CreateAgentConversationRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata_context` | [`ContextPayloadV2Input`](../../doc/models/context-payload-v2-input.md) | Required | Context for the conversation. |
| `conversation_settings` | [`ConversationSettingsInput`](../../doc/models/conversation-settings-input.md) | Required | Conversation settings. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_context": {
    "type": "answer",
    "answer_context": {
      "session_identifier": "session_identifier2",
      "generation_number": 48,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "liveboard_context": {
      "liveboard_identifier": "liveboard_identifier4",
      "visualization_identifier": "visualization_identifier6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "data_source_context": {
      "guid": "guid4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "conversation_settings": {
    "enable_contextual_change_analysis": false,
    "enable_natural_language_answer_generation": true,
    "enable_reasoning": false,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

