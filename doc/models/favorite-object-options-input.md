
# Favorite Object Options Input

Favorite object options.

*This model accepts additional fields of type Any.*

## Structure

`FavoriteObjectOptionsInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `include` | `bool` | Optional | Includes objects marked as favorite for the specified users.<br><br>**Default**: `False` |
| `user_identifiers` | `List[str]` | Optional | Unique ID or name of the users. If not specified, the favorite objects of current logged in user are returned. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "include": false,
  "user_identifiers": [
    "user_identifiers2"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

