
# Create Role Request

*This model accepts additional fields of type Any.*

## Structure

`CreateRoleRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Required | Unique name of the Role. |
| `description` | `str` | Optional | Description of the Role. |
| `privileges` | [`List[Privilege2]`](../../doc/models/privilege-2.md) | Optional | Privileges granted to the Role. See [Documentation](https://developers.thoughtspot.com/docs/rbac#_role_categories_and_privileges)for supported roles privileges. |
| `read_only` | `bool` | Optional | <div><span class="since-beta-tag">Version: 10.5.0.cl or later</span></div><br>Indicates whether the role is read only. A readonly role can neither be updated nor deleted.<br>**Default**: `False` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name0",
  "read_only": false,
  "description": "description0",
  "privileges": [
    "CAN_ACCESS_ANALYST_STUDIO"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

