
# Update Config Request

*This model accepts additional fields of type Any.*

## Structure

`UpdateConfigRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `username` | `str` | Optional | Username to authenticate connection to version control system |
| `access_token` | `str` | Optional | Access token corresponding to the user to authenticate connection to version control system |
| `org_identifier` | `str` | Optional | Applicable when Orgs is enabled in the cluster<br><br>List of Org ids or name. Provide value -1 for cluster level. Example : ["OrgID1-or-Name1", "OrgID2-or-Name2"]<br><br>Note: If no value is specified, then the configurations will be returned for all orgs the user has access to  <br/>  <span class="since-beta-tag">Version: 9.5.0.cl or later</span> |
| `branch_names` | `List[str]` | Optional | List the remote branches to configure. Example:[development, production] |
| `commit_branch_name` | `str` | Optional | Name of the remote branch where objects from this Thoughtspot instance will be versioned. <br/>  <span class="since-beta-tag">Version: 9.7.0.cl or later</span> |
| `enable_guid_mapping` | `bool` | Optional | Maintain mapping of guid for the deployment to an instance <br/>  <span class="since-beta-tag">Version: 9.4.0.cl or later</span> |
| `configuration_branch_name` | `str` | Optional | Name of the branch where the configuration files related to operations between Thoughtspot and version control repo should be maintained. <br/>  <span class="since-beta-tag">Version: 9.7.0.cl or later</span> |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "username": "username0",
  "access_token": "access_token8",
  "org_identifier": "org_identifier8",
  "branch_names": [
    "branch_names5",
    "branch_names6",
    "branch_names7"
  ],
  "commit_branch_name": "commit_branch_name0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

