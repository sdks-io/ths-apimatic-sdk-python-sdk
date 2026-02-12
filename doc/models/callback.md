
# Callback

CALLBACK Custom Action Type

*This model accepts additional fields of type Any.*

## Structure

`Callback`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reference` | `str` | Optional | Reference name of the SDK. By default, the value will be set to action name. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "reference": "reference8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

