
# Callback Input

CALLBACK Custom Action Type

*This model accepts additional fields of type Any.*

## Structure

`CallbackInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reference` | `str` | Optional | Reference name. By default, the value will be set to action name. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "reference": "reference4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

