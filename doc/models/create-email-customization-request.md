
# Create Email Customization Request

*This model accepts additional fields of type Any.*

## Structure

`CreateEmailCustomizationRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `template_properties` | [`TemplatePropertiesInputCreate`](../../doc/models/template-properties-input-create.md) | Required | Email customization configuration as key value pair |
| `org_identifier` | `str` | Optional | Unique ID or name of org <br/>  <span class="since-beta-tag">Version: 10.12.0.cl or later</span> |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "template_properties": {
    "cta_button_bg_color": "cta_button_bg_color8",
    "cta_text_font_color": "cta_text_font_color8",
    "primary_bg_color": "primary_bg_color0",
    "home_url": "home_url2",
    "logo_url": "logo_url6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "org_identifier": "org_identifier4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

