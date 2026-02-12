
# Script Src Urls

Script-src CSP settings.

*This model accepts additional fields of type Any.*

## Structure

`ScriptSrcUrls`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `enabled` | `bool` | Optional | Whether script-src customization is enabled. |
| `urls` | `List[str]` | Optional | Allowed URLs for script-src directive. Can only be set if enabled is true. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "enabled": false,
  "urls": [
    "urls5",
    "urls6",
    "urls7"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

