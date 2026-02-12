
# Login Request

*This model accepts additional fields of type Any.*

## Structure

`LoginRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `username` | `str` | Optional | Username of the ThoughtSpot user |
| `password` | `str` | Optional | Password of the user account |
| `org_identifier` | `str` | Optional | ID of the Org context to log in to. If Org ID is not specified, the user will be logged in to the Org context of their previous login session. |
| `remember_me` | `bool` | Optional | A flag to remember the user session. When set to true, a session cookie is created and used in subsequent API requests.<br><br>**Default**: `False` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "remember_me": false,
  "username": "username6",
  "password": "password8",
  "org_identifier": "org_identifier8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

