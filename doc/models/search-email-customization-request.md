
# Search Email Customization Request

*This model accepts additional fields of type Any.*

## Structure

`SearchEmailCustomizationRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `org_identifiers` | `List[str]` | Optional | Unique ID or name of org <br/>  <span class="since-beta-tag">Version: 10.12.0.cl or later</span> |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "org_identifiers": [
    "org_identifiers7",
    "org_identifiers8",
    "org_identifiers9"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

