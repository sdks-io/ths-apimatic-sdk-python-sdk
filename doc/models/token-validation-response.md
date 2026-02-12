
# Token Validation Response

*This model accepts additional fields of type Any.*

## Structure

`TokenValidationResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `creation_time_in_millis` | `float` | Required | Token creation time in milliseconds. |
| `expiration_time_in_millis` | `float` | Required | Token expiration time in milliseconds. |
| `scope` | [`Scope`](../../doc/models/scope.md) | Required | - |
| `valid_for_user_id` | `str` | Required | Username to whom the token is issued. |
| `token_type` | `str` | Required | Type of token. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "creation_time_in_millis": 2.98,
  "expiration_time_in_millis": 192.0,
  "scope": {
    "access_type": "access_type8",
    "org_id": 214,
    "metadata_id": "metadata_id2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "valid_for_user_id": "valid_for_user_id4",
  "token_type": "token_type0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

