
# Commit History Response

*This model accepts additional fields of type Any.*

## Structure

`CommitHistoryResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `committer` | [`CommiterType`](../../doc/models/commiter-type.md) | Required | - |
| `author` | [`AuthorType`](../../doc/models/author-type.md) | Required | - |
| `comment` | `str` | Required | Comments associated with the commit |
| `commit_time` | `str` | Required | Time at which the changes were committed. |
| `commit_id` | `str` | Required | SHA id associated with the commit |
| `branch` | `str` | Required | Branch where changes were committed |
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
  "comment": "comment8",
  "commit_time": "commit_time2",
  "commit_id": "commit_id8",
  "branch": "branch0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

