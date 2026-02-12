
# Get Relevant Questions Request

*This model accepts additional fields of type Any.*

## Structure

`GetRelevantQuestionsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata_context` | [`MetadataContext`](../../doc/models/metadata-context.md) | Required | metadata for the query to enable generation of relevant sub-questions; at least one context identifier is required. |
| `limit_relevant_questions` | `int` | Optional | Maximum number of relevant questions that is allowed in the response, default = 5. |
| `bypass_cache` | `bool` | Optional | If true, results are not returned from cache & calculated every time. |
| `query` | `str` | Required | A user query that requires breaking down into smaller, more manageable analytical questions to facilitate better understanding and analysis. |
| `ai_context` | [`AiContext`](../../doc/models/ai-context.md) | Optional | Additional context to guide the response. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata_context": {
    "data_source_identifiers": [
      "data_source_identifiers2",
      "data_source_identifiers3",
      "data_source_identifiers4"
    ],
    "answer_identifiers": [
      "answer_identifiers3",
      "answer_identifiers2"
    ],
    "conversation_identifier": "conversation_identifier6",
    "liveboard_identifiers": [
      "liveboard_identifiers7",
      "liveboard_identifiers8"
    ],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "limit_relevant_questions": 198,
  "bypass_cache": false,
  "query": "query6",
  "ai_context": {
    "instructions": [
      "instructions1",
      "instructions2"
    ],
    "content": [
      "content0",
      "content1"
    ],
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

