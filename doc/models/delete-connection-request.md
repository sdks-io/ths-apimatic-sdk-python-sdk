
# Delete Connection Request

*This model accepts additional fields of type Any.*

## Structure

`DeleteConnectionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `connection_identifier` | `str` | Required | Unique ID or name of the connection. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "connection_identifier": "connection_identifier6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

