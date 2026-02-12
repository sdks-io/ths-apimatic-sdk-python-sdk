
# Update Role Request

*This model accepts additional fields of type Any.*

## Structure

`UpdateRoleRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Required | Name of the Role. |
| `description` | `str` | Optional | Description of the Role. |
| `privileges` | [`List[Privilege8]`](../../doc/models/privilege-8.md) | Optional | Privileges granted to the role. See [Documentation](https://developers.thoughtspot.com/docs/rbac#_role_categories_and_privileges)for supported roles privileges. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name4",
  "description": "description4",
  "privileges": [
    "DEVELOPER",
    "DISABLE_PINBOARD_CREATION"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

