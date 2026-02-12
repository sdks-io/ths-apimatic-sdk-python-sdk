
# Csp Settings

CSP (Content Security Policy) settings.

*This model accepts additional fields of type Any.*

## Structure

`CspSettings`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `connect_src_urls` | `List[str]` | Optional | Allowed URLs for connect-src directive. |
| `font_src_urls` | `List[str]` | Optional | Allowed URLs for font-src directive. |
| `visual_embed_hosts` | `List[str]` | Optional | Allowed hosts for visual embed (frame-ancestors directive). |
| `iframe_src_urls` | `List[str]` | Optional | Allowed URLs for frame-src directive. |
| `img_src_urls` | `List[str]` | Optional | Allowed URLs for img-src directive. |
| `script_src_urls` | [`ScriptSrcUrls`](../../doc/models/script-src-urls.md) | Optional | Script-src CSP settings. |
| `style_src_urls` | `List[str]` | Optional | Allowed URLs for style-src directive. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "connect_src_urls": [
    "connect_src_urls1",
    "connect_src_urls2"
  ],
  "font_src_urls": [
    "font_src_urls8",
    "font_src_urls7"
  ],
  "visual_embed_hosts": [
    "visual_embed_hosts5",
    "visual_embed_hosts6",
    "visual_embed_hosts7"
  ],
  "iframe_src_urls": [
    "iframe_src_urls0"
  ],
  "img_src_urls": [
    "img_src_urls9",
    "img_src_urls0"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

