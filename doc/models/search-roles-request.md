
# Search Roles Request

*This model accepts additional fields of type Any.*

## Structure

`SearchRolesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `role_identifiers` | `List[str]` | Optional | unique ID or name of the Roles |
| `org_identifiers` | `List[str]` | Optional | Unique Id or name of the Organisation |
| `group_identifiers` | `List[str]` | Optional | Unique Id or name of the User Group |
| `privileges` | [`List[Privilege]`](../../doc/models/privilege.md) | Optional | Privileges assigned to the Role. See [Documentation](https://developers.thoughtspot.com/docs/rbac#_role_categories_and_privileges)for supported roles privileges. |
| `deprecated` | `bool` | Optional | Indicates whether the Role is deprecated. |
| `external` | `bool` | Optional | Indicates whether the Role is external |
| `shared_via_connection` | `bool` | Optional | Indicates whether the Role is shared via connection |
| `permissions` | [`List[Permission2]`](../../doc/models/permission-2.md) | Optional | Permission details of the Role |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "role_identifiers": [
    "role_identifiers4"
  ],
  "org_identifiers": [
    "org_identifiers7",
    "org_identifiers8",
    "org_identifiers9"
  ],
  "group_identifiers": [
    "group_identifiers2",
    "group_identifiers3",
    "group_identifiers4"
  ],
  "privileges": [
    "PREVIEW_THOUGHTSPOT_SAGE"
  ],
  "deprecated": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

