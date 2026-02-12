
# Groups Import List Input

*This model accepts additional fields of type Any.*

## Structure

`GroupsImportListInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `display_name` | `str` | Required | Unique display name of the group. |
| `group_identifier` | `str` | Required | Unique ID or name of the group. |
| `default_liveboard_identifiers` | `List[str]` | Optional | Unique ID of Liveboards that will be assigned as default Liveboards to the users in the group. |
| `description` | `str` | Optional | Description of the group. |
| `privileges` | [`List[Privilege1]`](../../doc/models/privilege-1.md) | Optional | Privileges that will be assigned to the group. |
| `sub_group_identifiers` | `List[str]` | Optional | Unique ID or name of the sub-groups to add to the group. |
| `mtype` | [`Type2`](../../doc/models/type-2.md) | Optional | Type of the group. |
| `user_identifiers` | `List[str]` | Optional | Unique ID or name of the users to assign to the group. |
| `visibility` | [`Visibility2`](../../doc/models/visibility-2.md) | Optional | Visibility of the group. The SHARABLE makes a group visible to other users and groups, and thus allows them to share objects. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "display_name": "display_name0",
  "group_identifier": "group_identifier8",
  "default_liveboard_identifiers": [
    "default_liveboard_identifiers1",
    "default_liveboard_identifiers2",
    "default_liveboard_identifiers3"
  ],
  "description": "description0",
  "privileges": [
    "SHAREWITHALL",
    "DATAMANAGEMENT",
    "USERMANAGEMENT"
  ],
  "sub_group_identifiers": [
    "sub_group_identifiers6",
    "sub_group_identifiers7"
  ],
  "type": "TEAM_GROUP",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

