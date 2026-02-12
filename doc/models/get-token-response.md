
# Get Token Response

*This model accepts additional fields of type Any.*

## Structure

`GetTokenResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `token` | `str` | Required | Bearer auth token. |
| `creation_time_in_millis` | `float` | Required | Token creation time in milliseconds. |
| `expiration_time_in_millis` | `float` | Required | Token expiration time in milliseconds. |
| `valid_for_user_id` | `str` | Required | Username to whom the token is issued. |
| `valid_for_username` | `str` | Required | Unique identifier of the user to whom the token is issued. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "token": "token8",
  "creation_time_in_millis": 144.36,
  "expiration_time_in_millis": 44.66,
  "valid_for_user_id": "valid_for_user_id0",
  "valid_for_username": "valid_for_username8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

