
# Object Id and Name

The object representation with ID and Name.

*This model accepts additional fields of type Any.*

## Structure

`ObjectIdAndName`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `str` | Optional | The unique identifier of the object. |
| `name` | `str` | Optional | Name of the object. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id8",
  "name": "name8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

