
# Variable Values

Variable values.

*This model accepts additional fields of type Any.*

## Structure

`VariableValues`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Required | The name of the existing formula variable. |
| `values` | List[str \| bool \| float] | Required | This is List of a container for any-of cases. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name4",
  "values": [
    "String7",
    "String8"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

