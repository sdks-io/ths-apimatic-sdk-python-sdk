
# Send Agent Message Request

*This model accepts additional fields of type Any.*

## Structure

`SendAgentMessageRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messages` | `List[str]` | Required | messages to be sent to the agent |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "messages": [
    "messages6",
    "messages7"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

