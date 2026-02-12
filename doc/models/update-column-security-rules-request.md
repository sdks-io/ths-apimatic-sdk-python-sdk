
# Update Column Security Rules Request

*This model accepts additional fields of type Any.*

## Structure

`UpdateColumnSecurityRulesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `identifier` | `str` | Optional | GUID or name of the table for which we want to create column security rules |
| `obj_identifier` | `str` | Optional | The object ID of the table |
| `clear_csr` | `bool` | Optional | If true, then all the secured columns will be marked as unprotected, and all the group associations will be removed |
| `column_security_rules` | [`List[ColumnSecurityRuleUpdate]`](../../doc/models/column-security-rule-update.md) | Required | Array where each object defines the security rule for a specific column |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "column_security_rules": [
    {
      "column_identifier": "column_identifier6",
      "is_unsecured": false,
      "group_access": [
        {
          "operation": "REPLACE",
          "group_identifiers": [
            "group_identifiers0"
          ],
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "operation": "REPLACE",
          "group_identifiers": [
            "group_identifiers0"
          ],
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "operation": "REPLACE",
          "group_identifiers": [
            "group_identifiers0"
          ],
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
    }
  ],
  "identifier": "identifier6",
  "obj_identifier": "obj_identifier0",
  "clear_csr": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

