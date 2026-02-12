
# Query Get Decomposed Query Request

*This model accepts additional fields of type Any.*

## Structure

`QueryGetDecomposedQueryRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `answer_ids` | `List[str]` | Optional | List of answer unique identifiers (GUIDs) whose data will be used to guide the response. |
| `content` | `List[str]` | Optional | User provided content like text data, csv data as a string message to provide context & potentially improve the quality of the response. |
| `conversation_id` | `str` | Optional | Unique identifier to denote current conversation. |
| `liveboard_ids` | `List[str]` | Optional | List of liveboard unique identifiers (GUIDs) whose data will be used to guide the response. |
| `max_decomposed_queries` | `int` | Optional | Maximum number of decomposed queries that is allowed in the response, default = 5. |
| `nls_request` | [`InputEurekaNlsRequest`](../../doc/models/input-eureka-nls-request.md) | Optional | NLSRequest object containing user query & instructions. |
| `worksheet_ids` | `List[str]` | Optional | List of worksheetIds to provide context for decomposing user query into analytical queries that can be run on them. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "answerIds": [
    "answerIds2",
    "answerIds3",
    "answerIds4"
  ],
  "content": [
    "content6",
    "content7"
  ],
  "conversationId": "conversationId4",
  "liveboardIds": [
    "liveboardIds2"
  ],
  "maxDecomposedQueries": 212,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

