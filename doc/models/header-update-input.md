
# Header Update Input

Favorite object options.

*This model accepts additional fields of type Any.*

## Structure

`HeaderUpdateInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `identifier` | `str` | Optional | Unique ID of a specified type to identify the header. |
| `obj_identifier` | `str` | Optional | Custom object identifier to uniquely identify header. |
| `mtype` | [`Type15`](../../doc/models/type-15.md) | Optional | Optional type of the header object. |
| `attributes` | [`List[HeaderAttributeInput]`](../../doc/models/header-attribute-input.md) | Required | List of attributes to update |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "attributes": [
    {
      "name": "name4",
      "value": "value6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "identifier": "identifier8",
  "obj_identifier": "obj_identifier8",
  "type": "LOGICAL_COLUMN",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

