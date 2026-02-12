
# Runtime Filters

Objects to apply the Runtime_Filters.

*This model accepts additional fields of type Any.*

## Structure

`RuntimeFilters`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `column_name` | `str` | Required | The column name to apply filter. |
| `values` | `List[str]` | Required | Value of the filters. |
| `operator` | [`Operator`](../../doc/models/operator.md) | Required | Operator value. Example: EQ |
| `persist` | `bool` | Optional | Flag to persist the runtime filters. <br/>  <span class="since-beta-tag">Version: 9.12.0.cl or later</span><br><br>**Default**: `False` |
| `objects` | [`List[UserObject]`](../../doc/models/user-object.md) | Optional | Object to apply the runtime filter. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "column_name": "column_name4",
  "values": [
    "values0",
    "values1"
  ],
  "operator": "EQ",
  "persist": false,
  "objects": [
    {
      "type": "LOGICAL_TABLE",
      "identifier": "identifier4",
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

