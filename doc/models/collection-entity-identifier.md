
# Collection Entity Identifier

Entity identifier with name.

*This model accepts additional fields of type Any.*

## Structure

`CollectionEntityIdentifier`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `identifier` | `str` | Optional | Unique identifier of the entity. |
| `name` | `str` | Optional | Name of the entity. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "identifier": "identifier6",
  "name": "name6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

