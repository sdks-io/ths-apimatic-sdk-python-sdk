
# Api Key Input

With API key auth, you send a key-value pair to the API either in the request headers or query parameters.

*This model accepts additional fields of type Any.*

## Structure

`ApiKeyInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `key` | `str` | Optional | Enter your key name |
| `value` | `str` | Optional | Enter you key value |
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

