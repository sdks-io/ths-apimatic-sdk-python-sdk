
# Variable Update Assignment Input

Input for variable value update in batch operations

*This model accepts additional fields of type Any.*

## Structure

`VariableUpdateAssignmentInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `variable_identifier` | `str` | Required | ID or Name of the variable |
| `variable_values` | `List[str]` | Required | Values of the variable |
| `operation` | [`Operation2`](../../doc/models/operation-2.md) | Required | Operation to perform |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "variable_identifier": "variable_identifier8",
  "variable_values": [
    "variable_values3",
    "variable_values4",
    "variable_values5"
  ],
  "operation": "ADD",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

