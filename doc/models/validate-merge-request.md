
# Validate Merge Request

*This model accepts additional fields of type Any.*

## Structure

`ValidateMergeRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `source_branch_name` | `str` | Required | Name of the branch from which changes need to be picked for validation |
| `target_branch_name` | `str` | Required | Name of the branch where files will be merged |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "source_branch_name": "source_branch_name2",
  "target_branch_name": "target_branch_name4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

