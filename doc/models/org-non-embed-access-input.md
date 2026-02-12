
# Org Non Embed Access Input

Input for org-level non-embed access configuration.

*This model accepts additional fields of type Any.*

## Structure

`OrgNonEmbedAccessInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `block_full_app_access` | `bool` | Optional | Block full application access for non-embedded usage. |
| `groups_identifiers_with_access` | `List[str]` | Optional | Group identifiers that are allowed non-embed full app access. Can only be set if block_full_app_access is true. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "block_full_app_access": false,
  "groups_identifiers_with_access": [
    "groups_identifiers_with_access5",
    "groups_identifiers_with_access6",
    "groups_identifiers_with_access7"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

