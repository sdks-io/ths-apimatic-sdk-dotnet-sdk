# Version Control

```csharp
VersionControlController versionControlController = client.VersionControlController;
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

```csharp
CommitBranchAsync(
    Models.CommitBranchRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CommitBranchRequest`](../../doc/models/commit-branch-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CommitResponse](../../doc/models/commit-response.md).

## Example Usage

```csharp
CommitBranchRequest body = new CommitBranchRequest
{
    Metadata = new List<MetadataObject>
    {
        new MetadataObject
        {
            Identifier = "identifier4",
        },
    },
    Comment = "comment0",
    DeleteAware = true,
};

try
{
    ApiResponse<CommitResponse> result = await versionControlController.CommitBranchAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ErrorResponseException)
    {
       // TODO: Handle ErrorResponseException exception here
    }
}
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

```csharp
CreateConfigAsync(
    Models.CreateConfigRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateConfigRequest`](../../doc/models/create-config-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.RepoConfigObject](../../doc/models/repo-config-object.md).

## Example Usage

```csharp
CreateConfigRequest body = new CreateConfigRequest
{
    RepositoryUrl = "repository_url6",
    Username = "username4",
    AccessToken = "access_token4",
    EnableGuidMapping = true,
};

try
{
    ApiResponse<RepoConfigObject> result = await versionControlController.CreateConfigAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ErrorResponseException)
    {
       // TODO: Handle ErrorResponseException exception here
    }
}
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

```csharp
DeleteConfigAsync(
    Models.DeleteConfigRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`DeleteConfigRequest`](../../doc/models/delete-config-request.md) | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
DeleteConfigRequest body = new DeleteConfigRequest
{
};

try
{
    await versionControlController.DeleteConfigAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ErrorResponseException)
    {
       // TODO: Handle ErrorResponseException exception here
    }
}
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

```csharp
DeployCommitAsync(
    Models.DeployCommitRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`DeployCommitRequest`](../../doc/models/deploy-commit-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [List<Models.DeployResponse>](../../doc/models/deploy-response.md).

## Example Usage

```csharp
DeployCommitRequest body = new DeployCommitRequest
{
    BranchName = "branch_name8",
    DeployType = DeployType.Delta,
    DeployPolicy = DeployPolicy.AllOrNone,
};

try
{
    ApiResponse<List<DeployResponse>> result = await versionControlController.DeployCommitAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ErrorResponseException)
    {
       // TODO: Handle ErrorResponseException exception here
    }
}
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

```csharp
RevertCommitAsync(
    string commitId,
    Models.RevertCommitRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `commitId` | `string` | Template, Required | Commit id to which the object should be reverted |
| `body` | [`RevertCommitRequest`](../../doc/models/revert-commit-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.RevertResponse](../../doc/models/revert-response.md).

## Example Usage

```csharp
string commitId = "commit_id4";
RevertCommitRequest body = new RevertCommitRequest
{
    RevertPolicy = RevertPolicy.AllOrNone,
};

try
{
    ApiResponse<RevertResponse> result = await versionControlController.RevertCommitAsync(
        commitId,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ErrorResponseException)
    {
       // TODO: Handle ErrorResponseException exception here
    }
}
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

```csharp
SearchCommitsAsync(
    Models.SearchCommitsRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchCommitsRequest`](../../doc/models/search-commits-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [List<Models.CommitHistoryResponse>](../../doc/models/commit-history-response.md).

## Example Usage

```csharp
SearchCommitsRequest body = new SearchCommitsRequest
{
    MetadataIdentifier = "metadata_identifier2",
};

try
{
    ApiResponse<List<CommitHistoryResponse>> result = await versionControlController.SearchCommitsAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ErrorResponseException)
    {
       // TODO: Handle ErrorResponseException exception here
    }
}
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

```csharp
SearchConfigAsync(
    Models.SearchConfigRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchConfigRequest`](../../doc/models/search-config-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [List<Models.RepoConfigObject>](../../doc/models/repo-config-object.md).

## Example Usage

```csharp
SearchConfigRequest body = new SearchConfigRequest
{
};

try
{
    ApiResponse<List<RepoConfigObject>> result = await versionControlController.SearchConfigAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ErrorResponseException)
    {
       // TODO: Handle ErrorResponseException exception here
    }
}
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

```csharp
UpdateConfigAsync(
    Models.UpdateConfigRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateConfigRequest`](../../doc/models/update-config-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.RepoConfigObject](../../doc/models/repo-config-object.md).

## Example Usage

```csharp
UpdateConfigRequest body = new UpdateConfigRequest
{
};

try
{
    ApiResponse<RepoConfigObject> result = await versionControlController.UpdateConfigAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ErrorResponseException)
    {
       // TODO: Handle ErrorResponseException exception here
    }
}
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

```csharp
ValidateMergeAsync(
    Models.ValidateMergeRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ValidateMergeRequest`](../../doc/models/validate-merge-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [List<Models.DeployResponse>](../../doc/models/deploy-response.md).

## Example Usage

```csharp
ValidateMergeRequest body = new ValidateMergeRequest
{
    SourceBranchName = "source_branch_name2",
    TargetBranchName = "target_branch_name4",
};

try
{
    ApiResponse<List<DeployResponse>> result = await versionControlController.ValidateMergeAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ErrorResponseException)
    {
       // TODO: Handle ErrorResponseException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |

