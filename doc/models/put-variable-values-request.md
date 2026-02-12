
# Put Variable Values Request

*This model accepts additional fields of type Any.*

## Structure

`PutVariableValuesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `operation` | [`Operation2`](../../doc/models/operation-2.md) | Optional | Operation to perform |
| `variable_assignment` | [`List[VariablePutAssignmentInput]`](../../doc/models/variable-put-assignment-input.md) | Required | Variable assignments |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "variable_assignment": [
    {
      "assigned_values": [
        "assigned_values1",
        "assigned_values0",
        "assigned_values9"
      ],
      "org_identifier": "org_identifier4",
      "principal_type": "USER",
      "principal_identifier": "principal_identifier0",
      "model_identifier": "model_identifier6",
      "priority": 226,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "operation": "ADD",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

