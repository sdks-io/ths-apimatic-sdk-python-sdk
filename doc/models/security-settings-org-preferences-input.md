
# Security Settings Org Preferences Input

Input for org-level security preferences configuration.
Note: cross-org operations are not supported currently.

*This model accepts additional fields of type Any.*

## Structure

`SecuritySettingsOrgPreferencesInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `org_identifier` | `str` | Required | Unique identifier or name of the org |
| `cors_whitelisted_urls` | `List[str]` | Optional | Allowed origins for CORS for this org. |
| `non_embed_access` | [`OrgNonEmbedAccessInput`](../../doc/models/org-non-embed-access-input.md) | Optional | Input for org-level non-embed access configuration. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "org_identifier": "org_identifier4",
  "cors_whitelisted_urls": [
    "cors_whitelisted_urls5",
    "cors_whitelisted_urls6",
    "cors_whitelisted_urls7"
  ],
  "non_embed_access": {
    "block_full_app_access": false,
    "groups_identifiers_with_access": [
      "groups_identifiers_with_access7",
      "groups_identifiers_with_access8"
    ],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

