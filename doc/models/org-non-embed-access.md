
# Org Non Embed Access

Org-level non-embed access configuration.

*This model accepts additional fields of type Any.*

## Structure

`OrgNonEmbedAccess`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `block_full_app_access` | `bool` | Optional | Block full application access for non-embedded usage. |
| `groups_with_access` | [`List[GroupInfo]`](../../doc/models/group-info.md) | Optional | Groups that have non-embed full app access. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "block_full_app_access": false,
  "groups_with_access": [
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
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

