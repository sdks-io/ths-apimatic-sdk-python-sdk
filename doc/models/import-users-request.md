
# Import Users Request

*This model accepts additional fields of type Any.*

## Structure

`ImportUsersRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `users` | [`List[ImportUser]`](../../doc/models/import-user.md) | Required | List of users needs to be imported. |
| `default_password` | `str` | Optional | The default password to assign to users if they do not have a password assigned in ThoughtSpot. |
| `dry_run` | `bool` | Optional | If true, the API performs a test operation and returns user IDs whose data will be edited after the import.<br><br>**Default**: `True` |
| `delete_unspecified_users` | `bool` | Optional | If set to true, removes the users that are not specified in the API request.<br><br>**Default**: `False` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "users": [
    {
      "user_identifier": "user_identifier2",
      "display_name": "display_name6",
      "account_type": "LOCAL_USER",
      "account_status": "ACTIVE",
      "notify_on_share": true,
      "password": "password0",
      "email": "email0",
      "org_identifiers": [
        "org_identifiers1",
        "org_identifiers2",
        "org_identifiers3"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "dry_run": true,
  "delete_unspecified_users": false,
  "default_password": "default_password4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

