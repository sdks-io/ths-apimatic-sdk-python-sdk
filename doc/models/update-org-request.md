
# Update Org Request

*This model accepts additional fields of type Any.*

## Structure

`UpdateOrgRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Optional | Name of the Org |
| `description` | `str` | Optional | Description of the Org |
| `user_identifiers` | `List[str]` | Optional | Add Users to an Org |
| `group_identifiers` | `List[str]` | Optional | Add Default Groups to an Org |
| `operation` | [`Operation6`](../../doc/models/operation-6.md) | Optional | Type of update operation. Default operation type is ADD<br><br>**Default**: `"ADD"` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "operation": "ADD",
  "name": "name4",
  "description": "description4",
  "user_identifiers": [
    "user_identifiers4",
    "user_identifiers5",
    "user_identifiers6"
  ],
  "group_identifiers": [
    "group_identifiers4",
    "group_identifiers5"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

