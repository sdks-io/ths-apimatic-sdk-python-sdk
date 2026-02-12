
# Column Security Rule Column

*This model accepts additional fields of type Any.*

## Structure

`ColumnSecurityRuleColumn`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Required | The unique identifier of the column |
| `name` | `str` | Required | The name of the column |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id2",
  "name": "name2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

