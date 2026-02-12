
# Variable Update Scope Input

Input for defining the scope of variable value assignments in batch update operations

*This model accepts additional fields of type Any.*

## Structure

`VariableUpdateScopeInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `org_identifier` | `str` | Required | The unique name of the org |
| `principal_type` | [`PrincipalType2`](../../doc/models/principal-type-2.md) | Optional | Type of principal to which the variable value applies. Use USER to assign values to a specific user, or USER_GROUP to assign values to a group. |
| `principal_identifier` | `str` | Optional | Unique ID or name of the principal |
| `model_identifier` | `str` | Optional | Unique ID or name of the model. Required for FORMULA_VARIABLE type to scope the variable value to a specific worksheet. |
| `priority` | `int` | Optional | The priority level for this scope assignment, used for conflict resolution when multiple values match. Higher priority values (larger numbers) take precedence. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "org_identifier": "org_identifier0",
  "principal_type": "USER",
  "principal_identifier": "principal_identifier4",
  "model_identifier": "model_identifier0",
  "priority": 238,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

