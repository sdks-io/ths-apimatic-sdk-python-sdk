
# Nl Instructions Info Input

*This model accepts additional fields of type Any.*

## Structure

`NlInstructionsInfoInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `instructions` | `List[str]` | Required | User instructions for natural language processing. |
| `scope` | `str` | Required, Constant | Scope of the instruction (USER or GLOBAL). Defaults to GLOBAL.<br><br>**Value**: `"GLOBAL"` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "instructions": [
    "instructions7"
  ],
  "scope": "GLOBAL",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

