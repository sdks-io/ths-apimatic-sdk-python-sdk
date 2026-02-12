
# Create User Group Request

*This model accepts additional fields of type Any.*

## Structure

`CreateUserGroupRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Required | Name of the group. The group name must be unique. |
| `display_name` | `str` | Required | Display name for the group. |
| `default_liveboard_identifiers` | `List[str]` | Optional | GUID of the Liveboards to assign as default Liveboards to the users in the group. |
| `description` | `str` | Optional | Description of the group |
| `privileges` | [`List[Privilege1]`](../../doc/models/privilege-1.md) | Optional | Privileges to assign to the group |
| `sub_group_identifiers` | `List[str]` | Optional | GUID or name of the sub groups. A subgroup is a group assigned to a parent group. |
| `mtype` | [`Type29`](../../doc/models/type-29.md) | Optional | Group type.<br><br>**Default**: `"LOCAL_GROUP"` |
| `user_identifiers` | `List[str]` | Optional | GUID or name of the users to assign to the group. |
| `visibility` | [`Visibility5`](../../doc/models/visibility-5.md) | Optional | Visibility of the group. To make a group visible to other users and groups,<br>set the visibility to SHAREABLE.<br><br>**Default**: `"SHARABLE"` |
| `role_identifiers` | `List[str]` | Optional | Role identifiers of the roles that should be assigned to the group. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name0",
  "display_name": "display_name0",
  "type": "LOCAL_GROUP",
  "visibility": "SHARABLE",
  "default_liveboard_identifiers": [
    "default_liveboard_identifiers3",
    "default_liveboard_identifiers4",
    "default_liveboard_identifiers5"
  ],
  "description": "description0",
  "privileges": [
    "ADMINISTRATION",
    "AUTHORING",
    "USERDATAUPLOADING"
  ],
  "sub_group_identifiers": [
    "sub_group_identifiers6"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

