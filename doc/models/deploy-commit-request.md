
# Deploy Commit Request

*This model accepts additional fields of type Any.*

## Structure

`DeployCommitRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `commit_id` | `str` | Optional | Commit_id against which the files should be picked to deploy.<br><br>Note: If no commit_id is specified, then the head of the branch is considered. |
| `branch_name` | `str` | Required | Name of the remote branch where changes should be picked |
| `deploy_type` | [`DeployType`](../../doc/models/deploy-type.md) | Optional | Indicates if all files or only modified file at specified commit point should be considered<br><br>**Default**: `"DELTA"` |
| `deploy_policy` | [`DeployPolicy`](../../doc/models/deploy-policy.md) | Optional | Define the policy to follow while importing TML in the ThoughtSpot environment. Use “ALL_OR_NONE” to cancel the deployment of all ThoughtSpot objects if at least one of them fails to import. Use “Partial” to import ThoughtSpot objects that validate successfully even if other objects in the same deploy operations fail to import.<br><br>**Default**: `"ALL_OR_NONE"` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "branch_name": "branch_name2",
  "deploy_type": "DELTA",
  "deploy_policy": "ALL_OR_NONE",
  "commit_id": "commit_id6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

