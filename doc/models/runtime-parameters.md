
# Runtime Parameters

Objects to apply the Runtime_Parameters.

*This model accepts additional fields of type Any.*

## Structure

`RuntimeParameters`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Required | The name of the parameter. |
| `values` | `List[str]` | Required | The array of values. |
| `persist` | `bool` | Optional | Flag to persist the parameters. <br/>  <span class="since-beta-tag">Version: 9.12.0.cl or later</span><br><br>**Default**: `False` |
| `objects` | [`List[UserObject]`](../../doc/models/user-object.md) | Optional | Object to apply the runtime parameter. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name8",
  "values": [
    "values2"
  ],
  "persist": false,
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
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

