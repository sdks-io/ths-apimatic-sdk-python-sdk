
# Connection Configuration Search Request

*This model accepts additional fields of type Any.*

## Structure

`ConnectionConfigurationSearchRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `connection_identifier` | `str` | Required | Unique ID or name of the connection. |
| `configuration_identifier` | `str` | Optional | Unique ID or name of the configuration. |
| `policy_type` | [`PolicyType1`](../../doc/models/policy-type-1.md) | Optional | Type of policy. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "connection_identifier": "connection_identifier8",
  "configuration_identifier": "configuration_identifier0",
  "policy_type": "NO_POLICY",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

