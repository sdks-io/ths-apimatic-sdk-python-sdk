
# Update User Group Request

*This model accepts additional fields of type Any.*

## Structure

`UpdateUserGroupRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Optional | Name of the group to modify. |
| `default_liveboard_identifiers` | `List[str]` | Optional | ID of the Liveboards to be assigned as default Liveboards to the users in the group. |
| `description` | `str` | Optional | Description for the group. |
| `display_name` | `str` | Optional | Display name of the group. |
| `privileges` | [`List[Privilege1]`](../../doc/models/privilege-1.md) | Optional | Privileges to assign to the group. |
| `sub_group_identifiers` | `List[str]` | Optional | GUID or name of the sub groups. A subgroup is a group assigned to a parent group. |
| `mtype` | [`Type31`](../../doc/models/type-31.md) | Optional | Type of the group |
| `user_identifiers` | `List[str]` | Optional | GUID or name of the users to assign to the group. |
| `visibility` | [`Visibility7`](../../doc/models/visibility-7.md) | Optional | Visibility of the group. To make a group visible to other users and<br>groups, set the visibility to SHAREABLE. |
| `role_identifiers` | `List[str]` | Optional | Role identifiers of the Roles that should be assigned to the group. |
| `operation` | [`Operation5`](../../doc/models/operation-5.md) | Optional | Type of update operation. Default operation type is REPLACE<br><br>**Default**: `"REPLACE"` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "operation": "REPLACE",
  "name": "name8",
  "default_liveboard_identifiers": [
    "default_liveboard_identifiers5",
    "default_liveboard_identifiers6",
    "default_liveboard_identifiers7"
  ],
  "description": "description2",
  "display_name": "display_name8",
  "privileges": [
    "LIVEBOARD_VERIFIER",
    "PREVIEW_THOUGHTSPOT_SAGE",
    "CAN_MANAGE_VERSION_CONTROL"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

