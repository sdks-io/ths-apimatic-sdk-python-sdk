
# Update Connection Request

*This model accepts additional fields of type Any.*

## Structure

`UpdateConnectionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `connection_identifier` | `str` | Required | Unique ID or name of the connection. |
| `name` | `str` | Optional | Updated name of the connection. |
| `description` | `str` | Optional | Updated description of the connection. |
| `data_warehouse_config` | `Any` | Optional | Configuration of the data warehouse in JSON. |
| `validate` | `bool` | Optional | Indicates whether to validate the connection details.<br><br>**Default**: `True` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "connection_identifier": "connection_identifier4",
  "validate": true,
  "name": "name8",
  "description": "description8",
  "data_warehouse_config": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

