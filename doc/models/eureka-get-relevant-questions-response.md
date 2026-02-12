
# Eureka Get Relevant Questions Response

*This model accepts additional fields of type Any.*

## Structure

`EurekaGetRelevantQuestionsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `relevant_questions` | [`List[EurekaRelevantQuestion]`](../../doc/models/eureka-relevant-question.md) | Optional | List of relevant questions that can be run on their respective data sources. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "relevant_questions": [
    {
      "query": "query8",
      "data_source_identifier": "data_source_identifier4",
      "data_source_name": "data_source_name8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "query": "query8",
      "data_source_identifier": "data_source_identifier4",
      "data_source_name": "data_source_name8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "query": "query8",
      "data_source_identifier": "data_source_identifier4",
      "data_source_name": "data_source_name8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

