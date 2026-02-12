
# Token

*This model accepts additional fields of type Any.*

## Structure

`Token`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `token` | `str` | Required | Bearer auth token. |
| `creation_time_in_millis` | `float` | Required | Token creation time in milliseconds. |
| `expiration_time_in_millis` | `float` | Required | Token expiration time in milliseconds. |
| `scope` | [`Scope`](../../doc/models/scope.md) | Required | - |
| `valid_for_user_id` | `str` | Required | Username to whom the token is issued. |
| `valid_for_username` | `str` | Required | Unique identifier of the user to whom the token is issued. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "token": "token0",
  "creation_time_in_millis": 67.78,
  "expiration_time_in_millis": 121.24,
  "scope": {
    "access_type": "access_type8",
    "org_id": 214,
    "metadata_id": "metadata_id2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "valid_for_user_id": "valid_for_user_id8",
  "valid_for_username": "valid_for_username6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

