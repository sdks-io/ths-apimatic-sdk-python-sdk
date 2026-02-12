
# Set Nl Instructions Request

*This model accepts additional fields of type Any.*

## Structure

`SetNlInstructionsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data_source_identifier` | `str` | Required | Unique ID or name of the data-model for which to set NL instructions. |
| `nl_instructions_info` | [`List[NlInstructionsInfoInput]`](../../doc/models/nl-instructions-info-input.md) | Required | List of NL instructions to set for the data-model. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "data_source_identifier": "data_source_identifier8",
  "nl_instructions_info": [
    {
      "instructions": [
        "instructions1",
        "instructions2",
        "instructions3"
      ],
      "scope": "GLOBAL",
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

