
# Security Settings Response

Response type for security settings search.

*This model accepts additional fields of type Any.*

## Structure

`SecuritySettingsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cluster_preferences` | [`SecuritySettingsClusterPreferences`](../../doc/models/security-settings-cluster-preferences.md) | Optional | Cluster-level security preferences. |
| `org_preferences` | [`List[SecuritySettingsOrgPreferences]`](../../doc/models/security-settings-org-preferences.md) | Optional | Org-level security preferences. |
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
  },
  "org_preferences": [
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
        "cors_whitelisted_urls1",
        "cors_whitelisted_urls2",
        "cors_whitelisted_urls3"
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

