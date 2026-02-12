
# Get Custom Access Token Request

*This model accepts additional fields of type Any.*

## Structure

`GetCustomAccessTokenRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `username` | `str` | Required | Username of the ThoughtSpot user. The username is stored in the `name` attribute of the user object. |
| `password` | `str` | Optional | Password of the user account |
| `secret_key` | `str` | Optional | The secret key string provided by the ThoughtSpot application server. ThoughtSpot generates a secret key when Trusted authentication is enabled. |
| `validity_time_in_sec` | `int` | Optional | Token validity duration in seconds<br><br>**Default**: `300` |
| `org_identifier` | `str` | Optional | ID or name of the Org context to log in to. If the Org ID or name is not specified but a secret key is provided, the user will be logged into the Org associated with the secret key. If neither the Org ID/name nor the secret key is provided, the user will be logged into the Org context from their previous login session. |
| `persist_option` | [`PersistOption`](../../doc/models/persist-option.md) | Required | Indicates whether the specified attributes should be persisted or not. RESET and NONE are not applicable if you are setting variable_values. |
| `filter_rules` | [`List[FilterRules]`](../../doc/models/filter-rules.md) | Optional | Filter rules. |
| `parameter_values` | [`List[ParameterValues]`](../../doc/models/parameter-values.md) | Optional | Allows developers to assign parameter values for existing parameters to a user at login. Note: Using parameter values for row level security use cases will ultimately be deprecated. Developers can still pass data security values via the Custom Access token via the variable_values field and create RLS rules based on custom variables. Please refer to the [ABAC via RLS documentation](https://developers.thoughtspot.com/docs/abac-user-parameters) for more details. |
| `variable_values` | [`List[VariableValues]`](../../doc/models/variable-values.md) | Optional | List of variable values where `name` references an existing formula variable and `values` is any value from the corresponding column. <br/>  <span class="since-beta-tag">Version: 10.14.0.cl or later</span> |
| `objects` | [`List[TokenAccessScopeObject]`](../../doc/models/token-access-scope-object.md) | Optional | Objects on which the parameter and variable values should be applied to |
| `email` | `str` | Optional | (just-in-time (JIT) provisioning)Email address of the user. Specify this attribute when creating a new user. |
| `display_name` | `str` | Optional | (just-in-time (JIT) provisioning) Indicates display name of the user. Specify this attribute when creating a new user. |
| `groups` | [`List[GroupObject]`](../../doc/models/group-object.md) | Optional | (just-in-time (JIT) provisioning) ID or name of the groups to which the newly created user belongs. Specify this attribute when creating a new user. |
| `auto_create` | `bool` | Optional | Creates a new user if the specified username does not exist in ThoughtSpot. To provision a user just-in-time (JIT), set this attribute to true.<br><br>Note: For JIT provisioning of a user, the secret_key is required. New formula variables won't be created.  <br/>  <span class="since-beta-tag">Version: 10.5.0.cl or later</span><br><br>**Default**: `True` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "username": "username6",
  "validity_time_in_sec": 300,
  "persist_option": "NONE",
  "auto_create": true,
  "password": "password8",
  "secret_key": "secret_key8",
  "org_identifier": "org_identifier8",
  "filter_rules": [
    {
      "column_name": "column_name0",
      "operator": "EQ",
      "values": [
        "String5",
        "String6"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "column_name": "column_name0",
      "operator": "EQ",
      "values": [
        "String5",
        "String6"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "column_name": "column_name0",
      "operator": "EQ",
      "values": [
        "String5",
        "String6"
      ],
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

