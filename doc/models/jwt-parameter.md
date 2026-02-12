
# Jwt Parameter

List of runtime parameters need to set during the session.

*This model accepts additional fields of type Any.*

## Structure

`JwtParameter`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `runtime_filter` | `Any` | Optional | Runtime filter parameter type in JWT. |
| `runtime_sort` | `Any` | Optional | Runtime sort parameter type in JWT. |
| `runtime_param_override` | `Any` | Optional | Runtime param override type in JWT. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "runtime_filter": {
    "key1": "val1",
    "key2": "val2"
  },
  "runtime_sort": {
    "key1": "val1",
    "key2": "val2"
  },
  "runtime_param_override": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

