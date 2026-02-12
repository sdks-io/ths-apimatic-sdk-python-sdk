
# Response Message

*This model accepts additional fields of type Any.*

## Structure

`ResponseMessage`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `session_identifier` | `str` | Optional | Unique identifier of the generated response. |
| `generation_number` | `int` | Optional | Generate number of the response. |
| `message_type` | `str` | Required, Constant | Type of the generated response.<br><br>**Value**: `"TSAnswer"` |
| `visualization_type` | [`VisualizationType`](../../doc/models/visualization-type.md) | Optional | Generated visualization type. |
| `tokens` | `str` | Optional | Tokens for the response. |
| `display_tokens` | `str` | Optional | User friendly tokens for the response. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "message_type": "TSAnswer",
  "session_identifier": "session_identifier2",
  "generation_number": 64,
  "visualization_type": "Chart",
  "tokens": "tokens4",
  "display_tokens": "display_tokens8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

