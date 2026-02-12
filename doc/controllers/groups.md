# Groups

```csharp
GroupsController groupsController = client.GroupsController;
```

## Class Name

`GroupsController`

## Methods

* [Create User Group](../../doc/controllers/groups.md#create-user-group)
* [Delete User Group](../../doc/controllers/groups.md#delete-user-group)
* [Import User Groups](../../doc/controllers/groups.md#import-user-groups)
* [Search User Groups](../../doc/controllers/groups.md#search-user-groups)
* [Update User Group](../../doc/controllers/groups.md#update-user-group)


# Create User Group

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Creates a group object in ThoughtSpot.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `GROUP_ADMINISTRATION` (**Can manage groups**) privilege is required.

#### About groups

Groups in ThoughtSpot are used by the administrators to define privileges and organize users based on their roles and access requirements. To know more about groups and privileges, see [ThoughtSpot Product Documentation](https://docs.thoughtspot.com/cloud/latest/groups-privileges).

#### Supported operations

The API endpoint lets you perform the following operations:

* Assign privileges
* Add users
* Define sharing visibility
* Add sub-groups
* Assign a default Liveboard

#### Endpoint URL

```csharp
CreateUserGroupAsync(
    Models.CreateUserGroupRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateUserGroupRequest`](../../doc/models/create-user-group-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UserGroupResponse](../../doc/models/user-group-response.md).

## Example Usage

```csharp
CreateUserGroupRequest body = new CreateUserGroupRequest
{
    Name = "name6",
    DisplayName = "display_name6",
    Type = Type29.LocalGroup,
    Visibility = Visibility5.Sharable,
};

try
{
    ApiResponse<UserGroupResponse> result = await groupsController.CreateUserGroupAsync(body);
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


# Delete User Group

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Removes the specified group object from the ThoughtSpot system.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `GROUP_ADMINISTRATION` (**Can manage groups**) privilege is required.

#### Endpoint URL

```csharp
DeleteUserGroupAsync(
    string groupIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupIdentifier` | `string` | Template, Required | GUID or name of the group. |

## Response Type

`Task`

## Example Usage

```csharp
string groupIdentifier = "group_identifier8";
try
{
    await groupsController.DeleteUserGroupAsync(groupIdentifier);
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


# Import User Groups

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Imports group objects from external databases into ThoughtSpot.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `GROUP_ADMINISTRATION` (**Can manage groups**) privilege is required.

During the import operation:

* If the specified group is not available in ThoughtSpot, it will be added to ThoughtSpot.
* If `delete_unspecified_groups` is set to `true`, the groups not specified in the API request, excluding administrator and system user groups, are deleted.
* If the specified groups are already available in ThoughtSpot, the object properties of these groups are modified and synchronized as per the input data in the API request.

A successful API call returns the object that represents the changes made in the ThoughtSpot system.

#### Endpoint URL

```csharp
ImportUserGroupsAsync(
    Models.ImportUserGroupsRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ImportUserGroupsRequest`](../../doc/models/import-user-groups-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ImportUserGroupsResponse](../../doc/models/import-user-groups-response.md).

## Example Usage

```csharp
ImportUserGroupsRequest body = new ImportUserGroupsRequest
{
    DeleteUnspecifiedGroups = false,
    DryRun = true,
};

try
{
    ApiResponse<ImportUserGroupsResponse> result = await groupsController.ImportUserGroupsAsync(body);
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


# Search User Groups

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Gets a list of user group objects from the ThoughtSpot system.

To get details of a specific user group, specify the user group GUID or name. You can also filter the API response based on User ID, Org ID, Role ID, type of group, sharing visibility, privileges assigned to the group, and the Liveboard IDs assigned to the users in the group.

Available to all users. Users with `ADMINISTRATION` (**Can administer ThoughtSpot**) privileges can view all users properties.

If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `GROUP_ADMINISTRATION` (**Can manage groups**) privilege is required.

**NOTE**: If you do not get precise results, try setting `record_size` to `-1` and `record_offset` to `0`.

#### Endpoint URL

```csharp
SearchUserGroupsAsync(
    Models.SearchUserGroupsRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchUserGroupsRequest`](../../doc/models/search-user-groups-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [List<Models.UserGroupResponse>](../../doc/models/user-group-response.md).

## Example Usage

```csharp
SearchUserGroupsRequest body = new SearchUserGroupsRequest
{
    RecordOffset = 0,
    RecordSize = 10,
    IncludeUsers = true,
    IncludeSubGroups = true,
};

try
{
    ApiResponse<List<UserGroupResponse>> result = await groupsController.SearchUserGroupsAsync(body);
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


# Update User Group

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Updates the properties of a group object in ThoughtSpot.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `GROUP_ADMINISTRATION` (**Can manage groups**) privilege is required.

#### Supported operations

This API endpoint lets you perform the following operations in a single API request:

* Edit [privileges](https://developers.thoughtspot.com/docs/?pageid=api-user-management#group-privileges)
* Add or remove users
* Change sharing visibility settings
* Add or remove sub-groups
* Assign a default Liveboard  or update the existing settings

#### Endpoint URL

```csharp
UpdateUserGroupAsync(
    string groupIdentifier,
    Models.UpdateUserGroupRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `groupIdentifier` | `string` | Template, Required | GUID or name of the group. |
| `body` | [`UpdateUserGroupRequest`](../../doc/models/update-user-group-request.md) | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
string groupIdentifier = "group_identifier8";
UpdateUserGroupRequest body = new UpdateUserGroupRequest
{
    Operation = Operation5.Replace,
};

try
{
    await groupsController.UpdateUserGroupAsync(
        groupIdentifier,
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

