
# Configure Security Settings Request

*This model accepts additional fields of type Any.*

## Structure

`ConfigureSecuritySettingsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cluster_preferences` | [`SecuritySettingsClusterPreferencesInput`](../../doc/models/security-settings-cluster-preferences-input.md) | Optional | Cluster-level security preferences. |
| `org_preferences` | [`List[SecuritySettingsOrgPreferencesInput]`](../../doc/models/security-settings-org-preferences-input.md) | Optional | Org-level security preferences for the current org. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "cluster_preferences": {
    "enable_partitioned_cookies": false,
    "cors_whitelisted_urls": [
      "cors_whitelisted_urls7",
      "cors_whitelisted_urls8"
    ],
    "csp_settings": {
      "connect_src_urls": [
        "connect_src_urls7",
        "connect_src_urls8"
      ],
      "font_src_urls": [
        "font_src_urls6",
        "font_src_urls7",
        "font_src_urls8"
      ],
      "visual_embed_hosts": [
        "visual_embed_hosts1",
        "visual_embed_hosts2",
        "visual_embed_hosts3"
      ],
      "iframe_src_urls": [
        "iframe_src_urls6"
      ],
      "img_src_urls": [
        "img_src_urls5",
        "img_src_urls4",
        "img_src_urls3"
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "saml_redirect_urls": [
      "saml_redirect_urls1"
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
  },
  "org_preferences": [
    {
      "org_identifier": "org_identifier0",
      "cors_whitelisted_urls": [
        "cors_whitelisted_urls1",
        "cors_whitelisted_urls2",
        "cors_whitelisted_urls3"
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

