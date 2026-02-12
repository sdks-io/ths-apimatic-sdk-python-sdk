
# Activate User Request

*This model accepts additional fields of type Any.*

## Structure

`ActivateUserRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `user_identifier` | `str` | Required | Unique ID or name of the user. |
| `auth_token` | `str` | Required | Auth token for the user. |
| `password` | `str` | Required | New password for the user to access the account. |
| `properties` | `str` | Optional | Properties of the user. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "user_identifier": "user_identifier4",
  "auth_token": "auth_token4",
  "password": "password2",
  "properties": "properties0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

