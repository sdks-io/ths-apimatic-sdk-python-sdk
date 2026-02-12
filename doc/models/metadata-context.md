
# Metadata Context

*This model accepts additional fields of type Any.*

## Structure

`MetadataContext`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data_source_identifiers` | `List[str]` | Optional | List of data_source_identifiers to provide context for breaking down user query into analytical queries that can be run on them. |
| `answer_identifiers` | `List[str]` | Optional | List of answer unique identifiers (GUIDs) whose data will be used to guide the response. |
| `conversation_identifier` | `str` | Optional | Unique identifier to denote current conversation. |
| `liveboard_identifiers` | `List[str]` | Optional | List of liveboard unique identifiers (GUIDs) whose data will be used to guide the response. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "data_source_identifiers": [
    "data_source_identifiers8",
    "data_source_identifiers9"
  ],
  "answer_identifiers": [
    "answer_identifiers1",
    "answer_identifiers2",
    "answer_identifiers3"
  ],
  "conversation_identifier": "conversation_identifier0",
  "liveboard_identifiers": [
    "liveboard_identifiers3"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

