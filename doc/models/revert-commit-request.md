
# Revert Commit Request

*This model accepts additional fields of type Any.*

## Structure

`RevertCommitRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata` | [`List[MetadataObject]`](../../doc/models/metadata-object.md) | Optional | Metadata objects. |
| `branch_name` | `str` | Optional | Name of the branch where the reverted version should be committed<br><br>Note: If no branch_name is specified, then the commit_branch_name will be considered. |
| `revert_policy` | [`RevertPolicy`](../../doc/models/revert-policy.md) | Optional | Policy to apply when reverting a commit. Valid values: [ALL_OR_NONE, PARTIAL]<br><br>**Default**: `"ALL_OR_NONE"` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "revert_policy": "ALL_OR_NONE",
  "metadata": [
    {
      "identifier": "identifier4",
      "type": "LIVEBOARD",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "identifier": "identifier4",
      "type": "LIVEBOARD",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "identifier": "identifier4",
      "type": "LIVEBOARD",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "branch_name": "branch_name6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

