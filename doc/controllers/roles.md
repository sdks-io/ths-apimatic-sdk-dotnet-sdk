# Roles

```csharp
RolesController rolesController = client.RolesController;
```

## Class Name

`RolesController`

## Methods

* [Create Role](../../doc/controllers/roles.md#create-role)
* [Delete Role](../../doc/controllers/roles.md#delete-role)
* [Search Roles](../../doc/controllers/roles.md#search-roles)
* [Update Role](../../doc/controllers/roles.md#update-role)


# Create Role

<span class="since-beta-tag">Version: 9.5.0.cl or later</span>

Creates a Role object in ThoughtSpot.

Available only if [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance. To create a Role, the `ROLE_ADMINISTRATION` (**Can manage roles**) privilege is required.

#### Endpoint URL

```csharp
CreateRoleAsync(
    Models.CreateRoleRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateRoleRequest`](../../doc/models/create-role-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.RoleResponse](../../doc/models/role-response.md).

## Example Usage

```csharp
CreateRoleRequest body = new CreateRoleRequest
{
    Name = "name6",
    ReadOnly = false,
};

try
{
    ApiResponse<RoleResponse> result = await rolesController.CreateRoleAsync(body);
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
| 400 | Invalid parameters. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Internal error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Delete Role

<span class="since-beta-tag">Version: 9.5.0.cl or later</span>

Deletes a Role object from the ThoughtSpot system.

Available only if [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance. To delete a Role, the `ROLE_ADMINISTRATION` (**Can manage roles**) privilege is required.

#### Endpoint URL

```csharp
DeleteRoleAsync(
    string roleIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `roleIdentifier` | `string` | Template, Required | Unique ID or name of the Role. ReadOnly roles cannot be deleted. |

## Response Type

`Task`

## Example Usage

```csharp
string roleIdentifier = "role_identifier6";
try
{
    await rolesController.DeleteRoleAsync(roleIdentifier);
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
| 500 | Internal error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Search Roles

<span class="since-beta-tag">Version: 9.5.0.cl or later</span>

Gets a list of Role objects from the ThoughtSpot system.

Available if [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance. To search for Roles, the `ROLE_ADMINISTRATION` (**Can manage roles**) privilege is required.

To get details of a specific Role object, specify the GUID or name. You can also filter the API response based on user group and Org identifiers, privileges assigned to the Role, and deprecation status.

#### Endpoint URL

```csharp
SearchRolesAsync(
    Models.SearchRolesRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchRolesRequest`](../../doc/models/search-roles-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [List<Models.SearchRoleResponse>](../../doc/models/search-role-response.md).

## Example Usage

```csharp
SearchRolesRequest body = new SearchRolesRequest
{
};

try
{
    ApiResponse<List<SearchRoleResponse>> result = await rolesController.SearchRolesAsync(body);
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
| 500 | Internal error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Update Role

<span class="since-beta-tag">Version: 9.5.0.cl or later</span>

Updates the properties of a Role object.

Available only if [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance. To update a Role, the `ROLE_ADMINISTRATION` (**Can manage roles**) privilege is required.

#### Endpoint URL

```csharp
UpdateRoleAsync(
    string roleIdentifier,
    Models.UpdateRoleRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `roleIdentifier` | `string` | Template, Required | Unique ID or name of the Role. |
| `body` | [`UpdateRoleRequest`](../../doc/models/update-role-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.RoleResponse](../../doc/models/role-response.md).

## Example Usage

```csharp
string roleIdentifier = "role_identifier6";
UpdateRoleRequest body = new UpdateRoleRequest
{
    Name = "name6",
};

try
{
    ApiResponse<RoleResponse> result = await rolesController.UpdateRoleAsync(
        roleIdentifier,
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

