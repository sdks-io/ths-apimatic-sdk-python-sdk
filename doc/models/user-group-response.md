
# User Group Response

*This model accepts additional fields of type Any.*

## Structure

`UserGroupResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `author_id` | `str` | Optional | The unique identifier of the object |
| `complete_detail` | `bool` | Optional | Indicates whether the response has complete detail of the group. |
| `content` | `Any` | Optional | Content details of the group |
| `creation_time_in_millis` | `float` | Optional | Creation time of the group in milliseconds |
| `default_liveboards` | [`List[UserGroup]`](../../doc/models/user-group.md) | Optional | Liveboards that are assigned as default Liveboards to the group. |
| `deleted` | `bool` | Optional | Indicates whether the group is deleted |
| `deprecated` | `bool` | Optional | Indicates whether the group is deprecated |
| `description` | `str` | Optional | Description of the group |
| `display_name` | `str` | Required | Display name of the group. |
| `external` | `bool` | Optional | Indicates whether the group is external |
| `generation_number` | `int` | Optional | Generation number of the group |
| `hidden` | `bool` | Optional | Indicates whether the group is hidden |
| `id` | `str` | Required | The unique identifier of the object |
| `index` | `int` | Optional | Index number of the group |
| `index_version` | `int` | Optional | Index version number of the group |
| `metadata_version` | `int` | Optional | Metadata version number of the group |
| `modification_time_in_millis` | `float` | Optional | Last modified time of the group in milliseconds. |
| `modifier_id` | `str` | Optional | The unique identifier of the object |
| `name` | `str` | Required | Name of the group. |
| `orgs` | [`List[UserGroup]`](../../doc/models/user-group.md) | Optional | Orgs in which group exists. |
| `owner_id` | `str` | Optional | The unique identifier of the object |
| `parent_type` | [`ParentType1`](../../doc/models/parent-type-1.md) | Optional | Parent type of the group. |
| `privileges` | `List[str]` | Optional | Privileges which are assigned to the group |
| `sub_groups` | [`List[UserGroup]`](../../doc/models/user-group.md) | Optional | Groups who are part of the group |
| `system_group` | `bool` | Optional | Indicates whether the group is a system group. |
| `tags` | [`List[UserGroup]`](../../doc/models/user-group.md) | Optional | Tags associated with the group. |
| `mtype` | [`Type2`](../../doc/models/type-2.md) | Optional | Type of the group. |
| `users` | [`List[UserGroup]`](../../doc/models/user-group.md) | Optional | Users who are part of the group. |
| `visibility` | [`Visibility2`](../../doc/models/visibility-2.md) | Required | Visibility of the group. The SHARABLE makes a group visible to other users and groups, and thus allows them to share objects. |
| `roles` | [`List[Role]`](../../doc/models/role.md) | Optional | List of roles assgined to the user |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "author_id": "author_id2",
  "complete_detail": false,
  "content": {
    "key1": "val1",
    "key2": "val2"
  },
  "creation_time_in_millis": 141.52,
  "default_liveboards": [
    {
      "id": "id2",
      "name": "name2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "id2",
      "name": "name2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "id2",
      "name": "name2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "display_name": "display_name2",
  "id": "id2",
  "name": "name2",
  "visibility": "SHARABLE",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

