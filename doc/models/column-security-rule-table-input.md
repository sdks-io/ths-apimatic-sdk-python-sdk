
# Column Security Rule Table Input

*This model accepts additional fields of type Any.*

## Structure

`ColumnSecurityRuleTableInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `identifier` | `str` | Optional | Name or GUID of the table |
| `obj_identifier` | `str` | Optional | Object ID of the table |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "identifier": "identifier4",
  "obj_identifier": "obj_identifier2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

