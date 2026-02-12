
# Search Role Response

Response for search role api should handle hidden privileges as well.

*This model accepts additional fields of type Any.*

## Structure

`SearchRoleResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | Unique Id of the role. |
| `name` | `str` | Required | Name of the role |
| `description` | `str` | Required | Description of the role |
| `groups_assigned_count` | `int` | Optional | number of groups assigned with this role |
| `orgs` | [`List[GenericInfo]`](../../doc/models/generic-info.md) | Optional | Orgs in which role exists. |
| `groups` | [`List[GenericInfo]`](../../doc/models/generic-info.md) | Optional | Details of groups assigned with this role |
| `privileges` | [`List[Privilege]`](../../doc/models/privilege.md) | Required | Privileges granted to the role. |
| `permission` | [`Permission`](../../doc/models/permission.md) | Optional | Permission details of the Role |
| `author_id` | `str` | Optional | Unique identifier of author of the role. |
| `modifier_id` | `str` | Optional | Unique identifier of modifier of the role. |
| `creation_time_in_millis` | `Any` | Optional | Creation time of the role in milliseconds. |
| `modification_time_in_millis` | `Any` | Optional | Last modified time of the role in milliseconds. |
| `deleted` | `bool` | Optional | Indicates whether the role is deleted. |
| `deprecated` | `bool` | Optional | Indicates whether the role is deprecated. |
| `external` | `bool` | Optional | Indicates whether the role is external. |
| `hidden` | `bool` | Optional | Indicates whether the role is hidden. |
| `shared_via_connection` | `bool` | Optional | Indicates whether the role is shared via connection |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id4",
  "name": "name4",
  "description": "description4",
  "groups_assigned_count": 14,
  "orgs": [
    {
      "id": "id6",
      "name": "name6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "id6",
      "name": "name6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "id6",
      "name": "name6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "groups": [
    {
      "id": "id6",
      "name": "name6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "id6",
      "name": "name6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "id6",
      "name": "name6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "privileges": [
    "RANALYSIS",
    "BYPASSRLS"
  ],
  "permission": "MODIFY",
  "author_id": "author_id4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

