
# Get Nl Instructions Request

*This model accepts additional fields of type Any.*

## Structure

`GetNlInstructionsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data_source_identifier` | `str` | Required | Unique ID or name of the data-model for which to retrieve NL instructions. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "data_source_identifier": "data_source_identifier8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

