
# Parameters List Item Input

*This model accepts additional fields of type Any.*

## Structure

`ParametersListItemInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `key` | `str` | Optional | Key for the url query parameter |
| `value` | `str` | Optional | Value for the url query parameter |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "key": "key0",
  "value": "value2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

