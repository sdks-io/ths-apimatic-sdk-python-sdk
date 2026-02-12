
# Delete Variables Request

*This model accepts additional fields of type Any.*

## Structure

`DeleteVariablesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `identifiers` | `List[str]` | Required | Unique id(s) or name(s) of the variable(s) to delete |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "identifiers": [
    "identifiers4",
    "identifiers5"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

