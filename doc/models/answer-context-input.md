
# Answer Context Input

*This model accepts additional fields of type Any.*

## Structure

`AnswerContextInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `session_identifier` | `str` | Required | Unique identifier of the answer session. |
| `generation_number` | `int` | Required | Generation number of the answer. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "session_identifier": "session_identifier4",
  "generation_number": 160,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

