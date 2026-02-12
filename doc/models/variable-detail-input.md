
# Variable Detail Input

Input for variable details in search

*This model accepts additional fields of type Any.*

## Structure

`VariableDetailInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `identifier` | `str` | Optional | Unique ID or name of the variable |
| `mtype` | [`Type9`](../../doc/models/type-9.md) | Optional | Type of variable |
| `name_pattern` | `str` | Optional | A pattern to match case-insensitive name of the variable. User % for a wildcard match |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "identifier": "identifier6",
  "type": "FORMULA_VARIABLE",
  "name_pattern": "name_pattern2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

