
# Column Security Rule Update

*This model accepts additional fields of type Any.*

## Structure

`ColumnSecurityRuleUpdate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `column_identifier` | `str` | Required | Column identifier (col_id or name) |
| `is_unsecured` | `bool` | Optional | If true, the column will be marked as unprotected and all groups associated with it will be removed |
| `group_access` | [`List[ColumnSecurityRuleGroupOperation]`](../../doc/models/column-security-rule-group-operation.md) | Optional | Array of group operation objects that specifies the actions for groups to be associated with a column |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "column_identifier": "column_identifier8",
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
```

