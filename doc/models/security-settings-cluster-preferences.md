
# Security Settings Cluster Preferences

Cluster-level security preferences.

*This model accepts additional fields of type Any.*

## Structure

`SecuritySettingsClusterPreferences`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `enable_partitioned_cookies` | `bool` | Optional | Support embedded access when third-party cookies are blocked. |
| `cors_whitelisted_urls` | `List[str]` | Optional | Allowed origins for CORS. |
| `csp_settings` | [`CspSettings`](../../doc/models/csp-settings.md) | Optional | CSP (Content Security Policy) settings. |
| `saml_redirect_urls` | `List[str]` | Optional | Allowed redirect hosts for SAML login. |
| `non_embed_access` | [`ClusterNonEmbedAccess`](../../doc/models/cluster-non-embed-access.md) | Optional | Cluster-level non-embed access configuration. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "enable_partitioned_cookies": false,
  "cors_whitelisted_urls": [
    "cors_whitelisted_urls7",
    "cors_whitelisted_urls8",
    "cors_whitelisted_urls9"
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
    "saml_redirect_urls3",
    "saml_redirect_urls2"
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

