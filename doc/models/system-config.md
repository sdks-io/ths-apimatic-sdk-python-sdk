
# System Config

*This model accepts additional fields of type Any.*

## Structure

`SystemConfig`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `onboarding_content_url` | `str` | Optional | - |
| `saml_enabled` | `bool` | Optional | - |
| `okta_enabled` | `bool` | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "onboarding_content_url": "onboarding_content_url0",
  "saml_enabled": false,
  "okta_enabled": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

