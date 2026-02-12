
# Create Variable Request

*This model accepts additional fields of type Any.*

## Structure

`CreateVariableRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mtype` | [`Type9`](../../doc/models/type-9.md) | Required | Type of variable |
| `name` | `str` | Required | Name of the variable. This is unique across the cluster. |
| `is_sensitive` | `bool` | Optional | If the variable contains sensitive values like passwords<br><br>**Default**: `False` |
| `data_type` | [`DataType`](../../doc/models/data-type.md) | Optional | Variable Data Type, only for formula_variable type, leave empty for others <br/>  <span class="since-beta-tag">Version: 10.15.0.cl or later</span> |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "FORMULA_VARIABLE",
  "name": "name2",
  "is_sensitive": false,
  "data_type": "INT64",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

