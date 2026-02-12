
# Search Orgs Request

*This model accepts additional fields of type Any.*

## Structure

`SearchOrgsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `org_identifier` | `str` | Optional | ID or name of the Org |
| `description` | `str` | Optional | Description of the Org |
| `visibility` | [`Visibility8`](../../doc/models/visibility-8.md) | Optional | Visibility of the Org |
| `status` | [`Status3`](../../doc/models/status-3.md) | Optional | Status of the Org |
| `user_identifiers` | `List[str]` | Optional | GUIDs or names of the users for which you want to retrieve the Orgs data |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "org_identifier": "org_identifier2",
  "description": "description0",
  "visibility": "SHOW",
  "status": "ACTIVE",
  "user_identifiers": [
    "user_identifiers0",
    "user_identifiers1"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

