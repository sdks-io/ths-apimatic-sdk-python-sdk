
# Create Connection Configuration Request

*This model accepts additional fields of type Any.*

## Structure

`CreateConnectionConfigurationRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Required | Unique name for the configuration. |
| `description` | `str` | Optional | Description of the configuration. |
| `connection_identifier` | `str` | Required | Unique ID or name of the connection. |
| `same_as_parent` | `bool` | Optional | Specifies whether the connection configuration should inherit all properties and authentication<br>type from its parent connection. This attribute is only applicable to parameterized connections.<br>When set to true, the configuration uses only the connection properties and authentication type<br>inherited from the parent. <br/>  <span class="since-beta-tag">Version: 26.2.0.cl or later</span><br><br>**Default**: `False` |
| `policy_process_options` | [`PolicyProcessOptionsInput`](../../doc/models/policy-process-options-input.md) | Optional | This attribute is only applicable to parameterized connections. Ensure that the policy is<br>set to Processes to allow the configuration to be used exclusively for system processes. <br/>  <span class="since-beta-tag">Version: 26.2.0.cl or later</span> |
| `authentication_type` | [`AuthenticationType`](../../doc/models/authentication-type.md) | Optional | Type of authentication used for the connection.<br><br>**Default**: `"SERVICE_ACCOUNT"` |
| `configuration` | `Any` | Required | Configuration properties in JSON. |
| `policy_type` | [`PolicyType1`](../../doc/models/policy-type-1.md) | Optional | Type of policy.<br><br>**Default**: `"NO_POLICY"` |
| `policy_principals` | `List[str]` | Optional | Unique ID or name of the User and User Groups. |
| `policy_processes` | [`List[PolicyProcess]`](../../doc/models/policy-process.md) | Optional | Action that the query performed on the data warehouse, such as SAGE_INDEXING and ROW_COUNT_STATS. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name6",
  "connection_identifier": "connection_identifier2",
  "same_as_parent": false,
  "authentication_type": "SERVICE_ACCOUNT",
  "configuration": {
    "key1": "val1",
    "key2": "val2"
  },
  "policy_type": "NO_POLICY",
  "description": "description6",
  "policy_process_options": {
    "impersonate_user": "impersonate_user6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

