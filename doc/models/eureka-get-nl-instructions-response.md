
# Eureka Get Nl Instructions Response

*This model accepts additional fields of type Any.*

## Structure

`EurekaGetNlInstructionsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `nl_instructions_info` | [`List[NlInstructionsInfo]`](../../doc/models/nl-instructions-info.md) | Required | List of NL instructions with their scopes. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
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

