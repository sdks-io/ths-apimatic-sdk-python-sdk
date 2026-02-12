
# Access Token

*This model accepts additional fields of type Any.*

## Structure

`AccessToken`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Optional | GUID of the auth token. |
| `token` | `str` | Required | Bearer auth token. |
| `org` | [`OrgInfo`](../../doc/models/org-info.md) | Required | - |
| `user` | [`UserInfo`](../../doc/models/user-info.md) | Required | - |
| `creation_time_in_millis` | `float` | Required | Token creation time in milliseconds. |
| `expiration_time_in_millis` | `float` | Required | Token expiration time in milliseconds. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id0",
  "token": "token6",
  "org": {
    "id": 36,
    "name": "name6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "user": {
    "id": "id0",
    "name": "name0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "creation_time_in_millis": 170.74,
  "expiration_time_in_millis": 18.28,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

