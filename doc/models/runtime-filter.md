
# Runtime Filter

List of runtime parameters need to set during the session.

*This model accepts additional fields of type Any.*

## Structure

`RuntimeFilter`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `runtime_filter` | `Any` | Optional | Runtime filter parameter type in JWT. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "runtime_filter": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

