
# Update System Config Request

*This model accepts additional fields of type Any.*

## Structure

`UpdateSystemConfigRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `configuration` | `Any` | Required | Configuration JSON with the key-value pair of configuration attributes to be updated. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "configuration": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

