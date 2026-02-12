
# Conversation Settings Input

*This model accepts additional fields of type Any.*

## Structure

`ConversationSettingsInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `enable_contextual_change_analysis` | `bool` | Optional | Enable contextual change analysis.<br><br>**Default**: `False` |
| `enable_natural_language_answer_generation` | `bool` | Optional | Enable natural language to answer generation.<br><br>**Default**: `True` |
| `enable_reasoning` | `bool` | Optional | Enable reasoning.<br><br>**Default**: `False` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "enable_contextual_change_analysis": false,
  "enable_natural_language_answer_generation": true,
  "enable_reasoning": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

