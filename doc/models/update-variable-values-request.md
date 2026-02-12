
# Update Variable Values Request

*This model accepts additional fields of type Any.*

## Structure

`UpdateVariableValuesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `variable_assignment` | [`List[VariableUpdateAssignmentInput]`](../../doc/models/variable-update-assignment-input.md) | Required | Array of variable assignment objects specifying the variable identifier, values to assign, and the operation type (ADD, REMOVE, REPLACE, or RESET) to perform on each variable. |
| `variable_value_scope` | [`List[VariableUpdateScopeInput]`](../../doc/models/variable-update-scope-input.md) | Required | Array of scope objects defining where the variable values apply, including organization context, optional principal constraints (user or group), model reference for formula variables, and priority for conflict resolution. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "variable_assignment": [
    {
      "variable_identifier": "variable_identifier8",
      "variable_values": [
        "variable_values3"
      ],
      "operation": "REPLACE",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "variable_value_scope": [
    {
      "org_identifier": "org_identifier4",
      "principal_type": "USER",
      "principal_identifier": "principal_identifier8",
      "model_identifier": "model_identifier4",
      "priority": 232,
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

