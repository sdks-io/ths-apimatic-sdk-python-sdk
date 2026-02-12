
# Create Email Customization Response

*This model accepts additional fields of type Any.*

## Structure

`CreateEmailCustomizationResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tenant_id` | `str` | Required | Tenant ID |
| `org` | [`OrgType`](../../doc/models/org-type.md) | Required | - |
| `name` | `str` | Required | Email customization name. |
| `template_properties` | `Any` | Required | Customization configuration for the email |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "tenant_id": "tenant_id8",
  "org": {
    "name": "name6",
    "id": 36,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "name": "name8",
  "template_properties": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

