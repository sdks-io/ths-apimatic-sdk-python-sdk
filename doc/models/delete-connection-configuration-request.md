
# Delete Connection Configuration Request

*This model accepts additional fields of type Any.*

## Structure

`DeleteConnectionConfigurationRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `configuration_identifier` | `str` | Required | Unique ID or name of the configuration. |
| `connection_identifier` | `str` | Required | Unique ID or name of the connection. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "configuration_identifier": "configuration_identifier4",
  "connection_identifier": "connection_identifier4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

