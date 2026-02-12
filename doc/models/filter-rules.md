
# Filter Rules

Filter Rules to be applied on Objects.

*This model accepts additional fields of type Any.*

## Structure

`FilterRules`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `column_name` | `str` | Required | The name of the column to apply the filter on. |
| `operator` | [`Operator1`](../../doc/models/operator-1.md) | Required | The operator to use for filtering. Example: EQ (equals), GT(greater than), etc. |
| `values` | List[str \| bool \| float] | Required | This is List of a container for any-of cases. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "column_name": "column_name8",
  "operator": "GT",
  "values": [
    "String5",
    "String4",
    "String3"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

