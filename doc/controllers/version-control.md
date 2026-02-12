# Version Control

```python
version_control_controller = client.version_control
```

## Class Name

`VersionControlController`

## Methods

* [Commit Branch](../../doc/controllers/version-control.md#commit-branch)
* [Create Config](../../doc/controllers/version-control.md#create-config)
* [Delete Config](../../doc/controllers/version-control.md#delete-config)
* [Deploy Commit](../../doc/controllers/version-control.md#deploy-commit)
* [Revert Commit](../../doc/controllers/version-control.md#revert-commit)
* [Search Commits](../../doc/controllers/version-control.md#search-commits)
* [Search Config](../../doc/controllers/version-control.md#search-config)
* [Update Config](../../doc/controllers/version-control.md#update-config)
* [Validate Merge](../../doc/controllers/version-control.md#validate-merge)


# Commit Branch

<span class="since-beta-tag">Version: 9.2.0.cl or later</span>

Commits TML files of metadata objects to the Git branch configured on your instance.

Requires at least edit access to objects used in the commit operation.

Before using this endpoint to push your commits:

* Enable Git integration on your instance.
* Make sure the Git repository and branch details are configured on your instance.

For more information, see [Git integration documentation](https://developers.thoughtspot.com/docs/git-integration).

#### Endpoint URL

```python
def commit_branch(self,
                 body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CommitBranchRequest`](../../doc/models/commit-branch-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CommitResponse`](../../doc/models/commit-response.md).

## Example Usage

```python
body = CommitBranchRequest(
    metadata=[
        MetadataObject(
            identifier='identifier4'
        )
    ],
    comment='comment0',
    delete_aware=True
)

result = version_control_controller.commit_branch(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Create Config

<span class="since-beta-tag">Version: 9.2.0.cl or later</span>

Allows you to connect a ThoughtSpot instance to a Git repository.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.

If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance on your instance, the `CAN_SETUP_VERSION_CONTROL` (**Can set up version control**) privilege.

You can use this API endpoint to connect your ThoughtSpot development and production environments to the development and production branches of a Git repository.

Before using this endpoint to connect your ThoughtSpot instance to a Git repository, check the following prerequisites:

* You have a Git repository. If you are using GitHub, make sure you have a valid account and an access token to connect ThoughtSpot to GitHub. For information about generating a token, see [GitHub Documentation](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens).

* Your access token has `repo` scope that grants full access to public and private repositories.

* Your Git repository has a branch that can be configured as a default branch in ThoughtSpot.

For more information, see [Git integration documentation](https://developers.thoughtspot.com/docs/?pageid=git-integration).

**Note**: ThoughtSpot supports only GitHub / itHub Enterprise for CI/CD.

#### Endpoint URL

```python
def create_config(self,
                 body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateConfigRequest`](../../doc/models/create-config-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`RepoConfigObject`](../../doc/models/repo-config-object.md).

## Example Usage

```python
body = CreateConfigRequest(
    repository_url='repository_url6',
    username='username4',
    access_token='access_token4',
    enable_guid_mapping=True
)

result = version_control_controller.create_config(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Delete Config

<span class="since-beta-tag">Version: 9.2.0.cl or later</span>

Deletes Git repository configuration from your ThoughtSpot instance.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.

If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance on your instance, the `CAN_SETUP_VERSION_CONTROL` (**Can set up version control**) privilege.

#### Endpoint URL

```python
def delete_config(self,
                 body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`DeleteConfigRequest`](../../doc/models/delete-config-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
body = DeleteConfigRequest()

result = version_control_controller.delete_config(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Deploy Commit

<span class="since-beta-tag">Version: 9.2.0.cl or later</span>

Allows you to deploy a commit and publish TML content to your ThoughtSpot instance.

Requires at least edit access to the objects used in the deploy operation.

The API deploys the head of the branch unless a `commit_id` is specified in the API request. If the branch name is not defined in the request, the default branch is considered for deploying commits.

For more information, see [Git integration documentation](https://developers.thoughtspot.com/docs/git-integration).

#### Endpoint URL

```python
def deploy_commit(self,
                 body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`DeployCommitRequest`](../../doc/models/deploy-commit-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`List[DeployResponse]`](../../doc/models/deploy-response.md).

## Example Usage

```python
body = DeployCommitRequest(
    branch_name='branch_name8',
    deploy_type=DeployType.DELTA,
    deploy_policy=DeployPolicy.ALL_OR_NONE
)

result = version_control_controller.deploy_commit(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Revert Commit

<span class="since-beta-tag">Version: 9.2.0.cl or later</span>

Reverts TML objects to a previous commit specified in the API request.

Requires at least edit access to objects.

In the API request, specify the `commit_id`. If the branch name is not specified in the request, the API will consider the default branch configured on your instance.

By default, the API reverts all objects. If the revert operation fails for one of the objects provided in the commit, the API returns an error and does not revert any object.

For more information, see [Git integration documentation](https://developers.thoughtspot.com/docs/git-integration).

#### Endpoint URL

```python
def revert_commit(self,
                 commit_id,
                 body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `commit_id` | `str` | Template, Required | Commit id to which the object should be reverted |
| `body` | [`RevertCommitRequest`](../../doc/models/revert-commit-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`RevertResponse`](../../doc/models/revert-response.md).

## Example Usage

```python
commit_id = 'commit_id4'

body = RevertCommitRequest(
    revert_policy=RevertPolicy.ALL_OR_NONE
)

result = version_control_controller.revert_commit(
    commit_id,
    body
)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Search Commits

<span class="since-beta-tag">Version: 9.2.0.cl or later</span>

Gets a list of commits for a given metadata object.

Requires `DATAMANAGEMENT` (**Can manage data**) privilege.

If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance on your instance, the `CAN_MANAGE_WORKSHEET_VIEWS_TABLES` (**Can manage data models**) privilege and edit access to the metadata objects.

#### Endpoint URL

```python
def search_commits(self,
                  body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchCommitsRequest`](../../doc/models/search-commits-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`List[CommitHistoryResponse]`](../../doc/models/commit-history-response.md).

## Example Usage

```python
body = SearchCommitsRequest(
    metadata_identifier='metadata_identifier2'
)

result = version_control_controller.search_commits(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Search Config

<span class="since-beta-tag">Version: 9.2.0.cl or later</span>

Gets Git repository connections configured on the ThoughtSpot instance.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.

If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance on your instance, the `CAN_SETUP_VERSION_CONTROL` (**Can set up version control**) privilege.

#### Endpoint URL

```python
def search_config(self,
                 body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchConfigRequest`](../../doc/models/search-config-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`List[RepoConfigObject]`](../../doc/models/repo-config-object.md).

## Example Usage

```python
body = SearchConfigRequest()

result = version_control_controller.search_config(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Update Config

<span class="since-beta-tag">Version: 9.2.0.cl or later</span>

Updates Git repository configuration settings.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.

If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance on your instance, the `CAN_SETUP_VERSION_CONTROL` (**Can set up version control**) privilege.

#### Endpoint URL

```python
def update_config(self,
                 body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateConfigRequest`](../../doc/models/update-config-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`RepoConfigObject`](../../doc/models/repo-config-object.md).

## Example Usage

```python
body = UpdateConfigRequest()

result = version_control_controller.update_config(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Validate Merge

<span class="since-beta-tag">Version: 9.2.0.cl or later</span>

Validates the content of your source branch against the objects in your destination environment.

Before merging content from your source branch to the destination branch, run this API operation from your destination environment and ensure that the changes from the source branch function in the destination environment.

Requires `DATAMANAGEMENT` (**Can manage data**) privilege.

If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance on your instance, the `CAN_MANAGE_WORKSHEET_VIEWS_TABLES` (**Can manage data models**) privilege and edit access to the metadata objects.

#### Endpoint URL

```python
def validate_merge(self,
                  body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ValidateMergeRequest`](../../doc/models/validate-merge-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`List[DeployResponse]`](../../doc/models/deploy-response.md).

## Example Usage

```python
body = ValidateMergeRequest(
    source_branch_name='source_branch_name2',
    target_branch_name='target_branch_name4'
)

result = version_control_controller.validate_merge(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |

