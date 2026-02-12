
# Parameter Values

Filter Rules to be applied on Objects.

*This model accepts additional fields of type Any.*

## Structure

`ParameterValues`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Required | The name of the column to apply the filter on. |
| `values` | List[str \| bool \| float] | Required | This is List of a container for any-of cases. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "name8",
  "values": [
    "String9",
    "String8",
    "String7"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

