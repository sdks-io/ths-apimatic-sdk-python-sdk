
# Value Scope Input

Input for filtering variable values by scope in search operations

*This model accepts additional fields of type Any.*

## Structure

`ValueScopeInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `org_identifier` | `str` | Optional | The unique name of the org |
| `principal_type` | [`PrincipalType`](../../doc/models/principal-type.md) | Optional | Type of principal to filter by. Use USER to filter values assigned to specific users, or USER_GROUP to filter values assigned to groups. |
| `principal_identifier` | `str` | Optional | Unique ID or name of the principal |
| `model_identifier` | `str` | Optional | Unique ID or name of the model to filter by. Applicable only for FORMULA_VARIABLE type. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "org_identifier": "org_identifier4",
  "principal_type": "USER",
  "principal_identifier": "principal_identifier8",
  "model_identifier": "model_identifier4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

