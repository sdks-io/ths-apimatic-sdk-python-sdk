
# Runtime Sort

List of runtime parameters need to set during the session.

*This model accepts additional fields of type Any.*

## Structure

`RuntimeSort`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `runtime_sort` | `Any` | Optional | Runtime sort parameter type in JWT. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "runtime_sort": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

