
# Get Full Access Token Request

*This model accepts additional fields of type Any.*

## Structure

`GetFullAccessTokenRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `username` | `str` | Required | Username of the ThoughtSpot user. The username is stored in the `name` attribute of the user object. |
| `password` | `str` | Optional | Password of the user account |
| `secret_key` | `str` | Optional | The secret key string provided by the ThoughtSpot application server. ThoughtSpot generates a secret key when Trusted authentication is enabled. |
| `validity_time_in_sec` | `int` | Optional | Token validity duration in seconds<br><br>**Default**: `300` |
| `org_id` | `int` | Optional | ID of the Org context to log in to. If the Org ID is not specified and secret key is provided then user will be logged into the org corresponding to the secret key, and if secret key is not provided then user will be logged in to the Org context of their previous login session. |
| `email` | `str` | Optional | Email address of the user. Specify this attribute when creating a new user (just-in-time (JIT) provisioning). |
| `display_name` | `str` | Optional | Indicates display name of the user. Use this parameter to provision a user just-in-time (JIT). |
| `auto_create` | `bool` | Optional | Creates a new user if the specified username does not already exist in ThoughtSpot. To provision a user just-in-time (JIT), set this attribute to true.<br><br>Note: For JIT provisioning of a user, the secret_key is required.<br><br>**Default**: `False` |
| `group_identifiers` | `List[str]` | Optional | ID or name of the groups to which the newly created user belongs. Use this parameter to provision a user just-in-time (JIT). |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "username": "username0",
  "validity_time_in_sec": 300,
  "auto_create": false,
  "password": "password4",
  "secret_key": "secret_key4",
  "org_id": 0,
  "email": "email6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

