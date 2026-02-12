
# Variable Put Assignment Input

Input for variable value put operations

*This model accepts additional fields of type Any.*

## Structure

`VariablePutAssignmentInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `assigned_values` | `List[str]` | Required | Values of the variable |
| `org_identifier` | `str` | Optional | The unique name of the org |
| `principal_type` | [`PrincipalType3`](../../doc/models/principal-type-3.md) | Optional | Principal type |
| `principal_identifier` | `str` | Optional | Unique ID or name of the principal |
| `model_identifier` | `str` | Optional | Unique ID of the model |
| `priority` | `int` | Optional | Priority level |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "assigned_values": [
    "assigned_values3",
    "assigned_values4",
    "assigned_values5"
  ],
  "org_identifier": "org_identifier8",
  "principal_type": "USER",
  "principal_identifier": "principal_identifier4",
  "model_identifier": "model_identifier2",
  "priority": 208,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

