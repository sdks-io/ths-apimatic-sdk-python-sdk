
# Template Properties Input Create

Email customization configuration properties

*This model accepts additional fields of type Any.*

## Structure

`TemplatePropertiesInputCreate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cta_button_bg_color` | `str` | Optional | Background color for call-to-action button in hex format |
| `cta_text_font_color` | `str` | Optional | Text color for call-to-action button in hex format |
| `primary_bg_color` | `str` | Optional | Primary background color in hex format |
| `home_url` | `str` | Optional | Home page URL (HTTP/HTTPS only) |
| `logo_url` | `str` | Optional | Logo image URL (HTTP/HTTPS only) |
| `font_family` | `str` | Optional | Font family for email content (e.g., Arial, sans-serif) |
| `product_name` | `str` | Optional | Product name to display |
| `footer_address` | `str` | Optional | Footer address text |
| `footer_phone` | `str` | Optional | Footer phone number |
| `replacement_value_for_liveboard` | `str` | Optional | Replacement value for Liveboard |
| `replacement_value_for_answer` | `str` | Optional | Replacement value for Answer |
| `replacement_value_for_spot_iq` | `str` | Optional | Replacement value for SpotIQ |
| `hide_footer_address` | `bool` | Optional | Whether to hide footer address |
| `hide_footer_phone` | `bool` | Optional | Whether to hide footer phone number |
| `hide_manage_notification` | `bool` | Optional | Whether to hide manage notification link |
| `hide_mobile_app_nudge` | `bool` | Optional | Whether to hide mobile app nudge |
| `hide_privacy_policy` | `bool` | Optional | Whether to hide privacy policy link |
| `hide_product_name` | `bool` | Optional | Whether to hide product name |
| `hide_ts_vocabulary_definitions` | `bool` | Optional | Whether to hide ThoughtSpot vocabulary definitions |
| `hide_notification_status` | `bool` | Optional | Whether to hide notification status |
| `hide_error_message` | `bool` | Optional | Whether to hide error message |
| `hide_unsubscribe_link` | `bool` | Optional | Whether to hide unsubscribe link |
| `hide_modify_alert` | `bool` | Optional | Whether to hide modify alert |
| `company_privacy_policy_url` | `str` | Optional | Company privacy policy URL (HTTP/HTTPS only) |
| `company_website_url` | `str` | Optional | Company website URL (HTTP/HTTPS only) |
| `contact_support_url` | `str` | Optional | Contact support url (HTTP/HTTPS only). <br/>  <span class="since-beta-tag">Version: 26.2.0.cl or later</span> |
| `hide_contact_support_url` | `bool` | Optional | Whether to hide contact support url. <br/>  <span class="since-beta-tag">Version: 26.2.0.cl or later</span> |
| `hide_logo_url` | `bool` | Optional | Whether to hide logo <br/>  <span class="since-beta-tag">Version: 26.4.0.cl or later</span> |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "cta_button_bg_color": "cta_button_bg_color0",
  "cta_text_font_color": "cta_text_font_color0",
  "primary_bg_color": "primary_bg_color8",
  "home_url": "home_url4",
  "logo_url": "logo_url4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

