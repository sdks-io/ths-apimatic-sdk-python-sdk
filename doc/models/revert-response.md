
# Revert Response

*This model accepts additional fields of type Any.*

## Structure

`RevertResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `committer` | [`CommiterType`](../../doc/models/commiter-type.md) | Optional | - |
| `author` | [`AuthorType`](../../doc/models/author-type.md) | Optional | - |
| `comment` | `str` | Optional | Comments associated with the commit |
| `commit_time` | `str` | Optional | Time at which the changes were committed. |
| `commit_id` | `str` | Optional | SHA id associated with the commit |
| `branch` | `str` | Optional | Branch where changes were committed |
| `committed_files` | [`List[CommitFileType]`](../../doc/models/commit-file-type.md) | Optional | Files that were pushed as part of this commit |
| `reverted_metadata` | [`List[RevertedMetadata]`](../../doc/models/reverted-metadata.md) | Optional | Metadata of reverted file of this commit |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "committer": {
    "email": "email2",
    "username": "username6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "author": {
    "email": "email6",
    "username": "username0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "comment": "comment2",
  "commit_time": "commit_time6",
  "commit_id": "commit_id2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

