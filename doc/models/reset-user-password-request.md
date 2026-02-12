
# Reset User Password Request

*This model accepts additional fields of type Any.*

## Structure

`ResetUserPasswordRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `new_password` | `str` | Required | New password for the user. |
| `user_identifier` | `str` | Required | GUID or name of the user. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "new_password": "new_password2",
  "user_identifier": "user_identifier2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

