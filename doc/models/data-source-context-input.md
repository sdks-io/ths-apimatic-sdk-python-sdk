
# Data Source Context Input

*This model accepts additional fields of type Any.*

## Structure

`DataSourceContextInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `guid` | `str` | Required | Unique identifier of the data source. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "guid": "guid0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

