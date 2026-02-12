
# Runtime Sorts

Objects to apply the Runtime_Sorts.

*This model accepts additional fields of type Any.*

## Structure

`RuntimeSorts`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `column_name` | `str` | Optional | The column name to apply filter. |
| `order` | [`Order5`](../../doc/models/order-5.md) | Optional | Order for the sort. |
| `persist` | `bool` | Optional | Flag to persist the runtime sorts. <br/>  <span class="since-beta-tag">Version: 9.12.0.cl or later</span><br><br>**Default**: `False` |
| `objects` | [`List[UserObject]`](../../doc/models/user-object.md) | Optional | Object to apply the runtime sort. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "persist": false,
  "column_name": "column_name8",
  "order": "ASC",
  "objects": [
    {
      "type": "LOGICAL_TABLE",
      "identifier": "identifier4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "type": "LOGICAL_TABLE",
      "identifier": "identifier4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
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

