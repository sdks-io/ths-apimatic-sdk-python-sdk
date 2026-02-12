
# Import User Groups Response

*This model accepts additional fields of type Any.*

## Structure

`ImportUserGroupsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groups_added` | [`List[UserGroup]`](../../doc/models/user-group.md) | Required | The groups which are added into the system. |
| `groups_deleted` | [`List[UserGroup]`](../../doc/models/user-group.md) | Required | The groups which are deleted from the system. |
| `groups_updated` | [`List[UserGroup]`](../../doc/models/user-group.md) | Required | The groups which are updated in the system. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "groups_added": [
    {
      "id": "id4",
      "name": "name4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "groups_deleted": [
    {
      "id": "id0",
      "name": "name0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "groups_updated": [
    {
      "id": "id6",
      "name": "name6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

