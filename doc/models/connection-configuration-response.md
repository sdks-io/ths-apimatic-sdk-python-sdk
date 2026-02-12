
# Connection Configuration Response

*This model accepts additional fields of type Any.*

## Structure

`ConnectionConfigurationResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `configuration_identifier` | `str` | Optional | - |
| `name` | `str` | Optional | - |
| `description` | `str` | Optional | - |
| `configuration` | `Any` | Optional | - |
| `policy_principals` | [`List[UserPrincipal]`](../../doc/models/user-principal.md) | Optional | - |
| `policy_processes` | [`List[PolicyProcess]`](../../doc/models/policy-process.md) | Optional | - |
| `disabled` | `bool` | Optional | - |
| `data_warehouse_type` | [`DataWarehouseType1`](../../doc/models/data-warehouse-type-1.md) | Optional | - |
| `policy_type` | [`PolicyType`](../../doc/models/policy-type.md) | Optional | - |
| `same_as_parent` | `bool` | Optional | - |
| `policy_process_options` | [`PolicyProcessOptions`](../../doc/models/policy-process-options.md) | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "configuration_identifier": "configuration_identifier8",
  "name": "name0",
  "description": "description0",
  "configuration": {
    "key1": "val1",
    "key2": "val2"
  },
  "policy_principals": [
    {
      "id": "id4",
      "name": "name4",
      "type": "type6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "id4",
      "name": "name4",
      "type": "type6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "id4",
      "name": "name4",
      "type": "type6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

