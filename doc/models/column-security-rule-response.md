
# Column Security Rule Response

*This model accepts additional fields of type Any.*

## Structure

`ColumnSecurityRuleResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `table_guid` | `str` | Optional | GUID of the table for which the column security rules are fetched |
| `obj_id` | `str` | Optional | Object ID of the table for which the column security rules are fetched |
| `column_security_rules` | [`List[ColumnSecurityRule]`](../../doc/models/column-security-rule.md) | Optional | Array containing column security rule objects |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "table_guid": "table_guid6",
  "obj_id": "obj_id6",
  "column_security_rules": [
    {
      "column": {
        "id": "id4",
        "name": "name4",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "groups": [
        {
          "id": "id6",
          "name": "name6",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "id": "id6",
          "name": "name6",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "id": "id6",
          "name": "name6",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "source_table_details": {
        "id": "id2",
        "name": "name2",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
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

