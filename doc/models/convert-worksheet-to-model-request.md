
# Convert Worksheet to Model Request

*This model accepts additional fields of type Any.*

## Structure

`ConvertWorksheetToModelRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `worksheet_ids` | `List[str]` | Optional | List of Worksheet IDs. |
| `exclude_worksheet_ids` | `List[str]` | Optional | List of Worksheet IDs to be excluded. |
| `convert_all` | `bool` | Optional | Indicates whether all the worksheet needs to be converted to models.<br><br>**Default**: `False` |
| `apply_changes` | `bool` | Optional | Indicates whether the changes should be applied to database.<br><br>**Default**: `False` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "convert_all": false,
  "apply_changes": false,
  "worksheet_ids": [
    "worksheet_ids2",
    "worksheet_ids3",
    "worksheet_ids4"
  ],
  "exclude_worksheet_ids": [
    "exclude_worksheet_ids7"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

