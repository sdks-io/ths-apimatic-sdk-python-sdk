
# Model Table List

*This model accepts additional fields of type Any.*

## Structure

`ModelTableList`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `model_name` | `str` | Required | Name of the Model. |
| `model_path` | `str` | Optional | Model directory path, this is optional param and required if there are duplicate models with the same name. |
| `tables` | `List[str]` | Required | List of Tables. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "model_name": "model_name4",
  "model_path": "model_path8",
  "tables": [
    "tables0",
    "tables1"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

