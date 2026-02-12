
# Commit Branch Request

*This model accepts additional fields of type Any.*

## Structure

`CommitBranchRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata` | [`List[MetadataObject]`](../../doc/models/metadata-object.md) | Required | Metadata objects. |
| `delete_aware` | `bool` | Optional | Delete the tml files from version control repo if it does not exist in the ThoughSpot instance<br><br>**Default**: `True` |
| `branch_name` | `str` | Optional | Name of the remote branch where object should be pushed<br><br>Note: If no branch_name is specified, then the commit_branch_name will be considered. |
| `comment` | `str` | Required | Comment to be added to the commit |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "metadata": [
    {
      "identifier": "identifier4",
      "type": "LIVEBOARD",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "delete_aware": true,
  "comment": "comment2",
  "branch_name": "branch_name6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

