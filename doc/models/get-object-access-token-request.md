
# Get Object Access Token Request

*This model accepts additional fields of type Any.*

## Structure

`GetObjectAccessTokenRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `username` | `str` | Required | Username of the ThoughtSpot user. The username is stored in the `name` attribute of the user object. |
| `object_id` | `str` | Optional | GUID of the ThoughtSpot metadata object that the user can access. The bearer will only have access to the object specified in the API request. |
| `password` | `str` | Optional | Password of the user account |
| `secret_key` | `str` | Optional | The secret key string provided by the ThoughtSpot application server. ThoughtSpot generates a secret key when Trusted authentication is enabled. |
| `validity_time_in_sec` | `int` | Optional | Token validity duration in seconds<br><br>**Default**: `300` |
| `org_id` | `int` | Optional | ID of the Org context to log in to. If the Org ID is not specified and secret key is provided then user will be logged into the org corresponding to the secret key, and if secret key is not provided then user will be logged in to the Org context of their previous login session. |
| `email` | `str` | Optional | Email address of the user. Specify this attribute when creating a new user (just-in-time (JIT) provisioning). |
| `display_name` | `str` | Optional | Display name of the user. Specify this attribute when creating a new user (just-in-time (JIT) provisioning). |
| `auto_create` | `bool` | Optional | Creates a new user if the specified username does not exist in ThoughtSpot. To provision a user just-in-time (JIT), set this attribute to true.<br><br>Note: For JIT provisioning of a user, the secret_key is required.<br><br>**Default**: `False` |
| `group_identifiers` | `List[str]` | Optional | Unique ID or name of the groups to which you want to assign the new user. You can specify this attribute to dynamically assign privileges during just-in-time (JIT) provisioning. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "username": "username6",
  "validity_time_in_sec": 300,
  "auto_create": false,
  "object_id": "object_id4",
  "password": "password0",
  "secret_key": "secret_key0",
  "org_id": 86,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

