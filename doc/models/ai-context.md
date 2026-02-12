
# Ai Context

*This model accepts additional fields of type Any.*

## Structure

`AiContext`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `instructions` | `List[str]` | Optional | User specific text instructions sent to AI system for processing the query. |
| `content` | `List[str]` | Optional | User provided content like text data, csv data as a string message to provide context & potentially improve the quality of the response. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "instructions": [
    "instructions1"
  ],
  "content": [
    "content8"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

