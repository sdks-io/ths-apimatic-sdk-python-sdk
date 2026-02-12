
# Delete Org Email Customization Request

*This model accepts additional fields of type Any.*

## Structure

`DeleteOrgEmailCustomizationRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `org_identifiers` | `List[str]` | Optional | Unique identifier of the organization. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "org_identifiers": [
    "org_identifiers1",
    "org_identifiers2",
    "org_identifiers3"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

