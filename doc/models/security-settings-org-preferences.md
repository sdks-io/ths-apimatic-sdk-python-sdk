
# Security Settings Org Preferences

Org-level security preferences.

*This model accepts additional fields of type Any.*

## Structure

`SecuritySettingsOrgPreferences`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `org` | [`SecuritySettingsOrgDetails`](../../doc/models/security-settings-org-details.md) | Optional | Org details for security settings. |
| `cors_whitelisted_urls` | `List[str]` | Optional | Allowed origins for CORS for this org. |
| `non_embed_access` | [`OrgNonEmbedAccess`](../../doc/models/org-non-embed-access.md) | Optional | Org-level non-embed access configuration. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "org": {
    "id": 36,
    "name": "name6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "cors_whitelisted_urls": [
    "cors_whitelisted_urls7",
    "cors_whitelisted_urls8",
    "cors_whitelisted_urls9"
  ],
  "non_embed_access": {
    "block_full_app_access": false,
    "groups_with_access": [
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
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

