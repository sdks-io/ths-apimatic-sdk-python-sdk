
# Repo Config Object

*This model accepts additional fields of type Any.*

## Structure

`RepoConfigObject`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `repository_url` | `str` | Optional | Remote repository URL configured |
| `username` | `str` | Optional | Username to authenticate connection to the version control system |
| `commit_branch_name` | `str` | Optional | Name of the remote branch where objects from this Thoughtspot instance will be versioned. |
| `branches` | `List[str]` | Optional | Branches that have been pulled in local repository |
| `enable_guid_mapping` | `bool` | Optional | Maintain mapping of guid for the deployment to an instance |
| `configuration_branch_name` | `str` | Optional | Name of the branch where the configuration files related to operations between Thoughtspot and version control repo should be maintained. |
| `org` | [`Org`](../../doc/models/org.md) | Optional | The current Org context of the user. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "repository_url": "repository_url0",
  "username": "username0",
  "commit_branch_name": "commit_branch_name0",
  "branches": [
    "branches8",
    "branches9"
  ],
  "enable_guid_mapping": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

