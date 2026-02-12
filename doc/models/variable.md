
# Variable

Variable object

*This model accepts additional fields of type Any.*

## Structure

`Variable`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | Unique identifier of the variable |
| `name` | `str` | Required | Name of the variable |
| `variable_type` | [`VariableType`](../../doc/models/variable-type.md) | Optional | Type of the variable |
| `sensitive` | `bool` | Optional | If the variable is sensitive |
| `values` | [`List[VariableValue]`](../../doc/models/variable-value.md) | Optional | Values of the variable |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id4",
  "name": "name4",
  "variable_type": "CONNECTION_PROPERTY_PER_PRINCIPAL",
  "sensitive": false,
  "values": [
    {
      "value": "value2",
      "value_list": [
        "value_list1",
        "value_list0",
        "value_list9"
      ],
      "org_identifier": "org_identifier8",
      "principal_type": "USER",
      "principal_identifier": "principal_identifier2",
      "model_identifier": "model_identifier8",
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

