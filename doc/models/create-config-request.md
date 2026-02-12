
# Create Config Request

*This model accepts additional fields of type Any.*

## Structure

`CreateConfigRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `repository_url` | `str` | Required | URL for connecting to remote repository |
| `username` | `str` | Required | Username to authenticate connection to remote repository |
| `access_token` | `str` | Required | Access token corresponding to the user to authenticate connection to remote repository |
| `org_identifier` | `str` | Optional | Applicable when Orgs is enabled in the cluster<br><br>List of Org ids or name. Provide value -1 for cluster level. Example : ["OrgID1-or-Name1", "OrgID2-or-Name2"]<br><br>Note: If no value is specified, then the configurations will be returned for all orgs the user has access to  <br/>  <span class="since-beta-tag">Version: 9.5.0.cl or later</span> |
| `branch_names` | `List[str]` | Optional | List the remote branches to configure. Example:[development, production] |
| `commit_branch_name` | `str` | Optional | Name of the remote branch where objects from this Thoughtspot instance will be versioned. <br/>  <span class="since-beta-tag">Version: 9.7.0.cl or later</span> |
| `enable_guid_mapping` | `bool` | Optional | Maintain mapping of guid for the deployment to an instance <br/>  <span class="since-beta-tag">Version: 9.4.0.cl or later</span><br><br>**Default**: `True` |
| `configuration_branch_name` | `str` | Optional | Name of the branch where the configuration files related to operations between Thoughtspot and version control repo should be maintained.<br><br>Note: If no branch name is specified, then by default, ts_config_files branch is considered. Ensure this branch exists before configuration. <br/>  <span class="since-beta-tag">Version: 9.7.0.cl or later</span> |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "repository_url": "repository_url2",
  "username": "username2",
  "access_token": "access_token0",
  "enable_guid_mapping": true,
  "org_identifier": "org_identifier0",
  "branch_names": [
    "branch_names7"
  ],
  "commit_branch_name": "commit_branch_name2",
  "configuration_branch_name": "configuration_branch_name8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

