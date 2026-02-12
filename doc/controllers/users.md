# Users

```csharp
UsersController usersController = client.UsersController;
```

## Class Name

`UsersController`

## Methods

* [Activate User](../../doc/controllers/users.md#activate-user)
* [Change User Password](../../doc/controllers/users.md#change-user-password)
* [Create User](../../doc/controllers/users.md#create-user)
* [Deactivate User](../../doc/controllers/users.md#deactivate-user)
* [Delete User](../../doc/controllers/users.md#delete-user)
* [Force Logout Users](../../doc/controllers/users.md#force-logout-users)
* [Import Users](../../doc/controllers/users.md#import-users)
* [Reset User Password](../../doc/controllers/users.md#reset-user-password)
* [Search Users](../../doc/controllers/users.md#search-users)
* [Update User](../../doc/controllers/users.md#update-user)


# Activate User

<span class="since-beta-tag">Version: 9.7.0.cl or later</span>

Activates a deactivated user account.

Requires `ADMINISTRATION` (**Can administer Thoughtspot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `USER_ADMINISTRATION` (**Can manage users**) privilege is required.

To activate an inactive user account, the API request body must include the following information:

- Username or the GUID of the user account.
- Auth token generated for the deactivated user. The auth token is sent in the API response when a user is deactivated.
- Password for the user account.

#### Endpoint URL

```csharp
ActivateUserAsync(
    Models.ActivateUserRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ActivateUserRequest`](../../doc/models/activate-user-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.User](../../doc/models/user.md).

## Example Usage

```csharp
ActivateUserRequest body = new ActivateUserRequest
{
    UserIdentifier = "user_identifier2",
    AuthToken = "auth_token2",
    Password = "password0",
};

try
{
    ApiResponse<User> result = await usersController.ActivateUserAsync(body);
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


# Change User Password

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Updates the current password of the user.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `USER_ADMINISTRATION` (**Can manage users**) privilege is required.

#### Endpoint URL

```csharp
ChangeUserPasswordAsync(
    Models.ChangeUserPasswordRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ChangeUserPasswordRequest`](../../doc/models/change-user-password-request.md) | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
ChangeUserPasswordRequest body = new ChangeUserPasswordRequest
{
    CurrentPassword = "current_password2",
    NewPassword = "new_password2",
    UserIdentifier = "user_identifier2",
};

try
{
    await usersController.ChangeUserPasswordAsync(body);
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


# Create User

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Creates a user in ThoughtSpot.

The API endpoint allows you to configure several user properties such as email address, account status, share notification preferences, and sharing visibility. You can provision the user to [groups](https://docs.thoughtspot.com/cloud/latest/groups-privileges) and [Orgs](https://docs.thoughtspot.com/cloud/latest/orgs-overview). You can also add Liveboard, Answer, and Worksheet objects to the user’s favorites list, assign a default Liveboard for the user, and set user preferences.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `USER_ADMINISTRATION` (**Can manage users**) privilege is required.

#### Endpoint URL

```csharp
CreateUserAsync(
    Models.CreateUserRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateUserRequest`](../../doc/models/create-user-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.User](../../doc/models/user.md).

## Example Usage

```csharp
CreateUserRequest body = new CreateUserRequest
{
    Name = "name6",
    DisplayName = "display_name6",
    Email = "email0",
    AccountType = AccountType2.LocalUser,
    AccountStatus = AccountStatus2.Active,
    Visibility = Visibility9.Sharable,
    NotifyOnShare = true,
    ShowOnboardingExperience = true,
    OnboardingExperienceCompleted = false,
};

try
{
    ApiResponse<User> result = await usersController.CreateUserAsync(body);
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


# Deactivate User

<span class="since-beta-tag">Version: 9.7.0.cl or later</span>

Deactivates a user account.

Requires `ADMINISTRATION` (**Can administer Thoughtspot**) privilege. If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `USER_ADMINISTRATION` (**Can manage users**) privilege is required.

To deactivate a user account, the API request body must include the following information:

- Username or the GUID of the user account
- Base URL of the ThoughtSpot instance

If the API request is successful, ThoughtSpot returns the activation URL in the response. The activation URL is valid for 14 days and can be used to re-activate the account and reset the password of the deactivated account.

#### Endpoint URL

```csharp
DeactivateUserAsync(
    Models.DeactivateUserRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`DeactivateUserRequest`](../../doc/models/deactivate-user-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ResponseActivationUrl](../../doc/models/response-activation-url.md).

## Example Usage

```csharp
DeactivateUserRequest body = new DeactivateUserRequest
{
    UserIdentifier = "user_identifier2",
    BaseUrl = "base_url0",
};

try
{
    ApiResponse<ResponseActivationUrl> result = await usersController.DeactivateUserAsync(body);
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


# Delete User

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Deletes a user from the ThoughtSpot system.

If you want to remove a user from a specific Org but not from ThoughtSpot, update the group and Org mapping properties of the user object via a POST API call to the [/api/rest/2.0/users/{user_identifier}/update](#/http/api-endpoints/users/update-user) endpoint.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `USER_ADMINISTRATION` (**Can manage users**) privilege is required.

#### Endpoint URL

```csharp
DeleteUserAsync(
    string userIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userIdentifier` | `string` | Template, Required | GUID / name of the user |

## Response Type

`Task`

## Example Usage

```csharp
string userIdentifier = "user_identifier6";
try
{
    await usersController.DeleteUserAsync(userIdentifier);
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


# Force Logout Users

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Enforces logout on current user sessions.

Use this API with caution as it may invalidate active user sessions and force users to re-login. Make sure you specify the usernames or GUIDs. If you pass null values in the API call, all user sessions on your cluster become invalid, and the users are forced to re-login.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `USER_ADMINISTRATION` (**Can manage users**) privilege is required.

#### Endpoint URL

```csharp
ForceLogoutUsersAsync(
    Models.ForceLogoutUsersRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ForceLogoutUsersRequest`](../../doc/models/force-logout-users-request.md) | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
ForceLogoutUsersRequest body = new ForceLogoutUsersRequest
{
};

try
{
    await usersController.ForceLogoutUsersAsync(body);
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


# Import Users

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Imports user data from external databases into ThoughtSpot. During the user import operation:

* If the specified users are not available in ThoughtSpot, the users are created and assigned a default password. Defining a `default_password` in the API request is optional.
* If `delete_unspecified_users` is set to `true`, the users not specified in the API request, excluding the `tsadmin`, `guest`, `system` and `su` users, are deleted.
* If the specified user objects are already available in ThoughtSpot, the object properties are updated and synchronized as per the input data in the API request.

A successful API call returns the object that represents the changes made in the ThoughtSpot system.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `USER_ADMINISTRATION` (**Can manage users**) privilege is required.

#### Endpoint URL

```csharp
ImportUsersAsync(
    Models.ImportUsersRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ImportUsersRequest`](../../doc/models/import-users-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ImportUsersResponse](../../doc/models/import-users-response.md).

## Example Usage

```csharp
ImportUsersRequest body = new ImportUsersRequest
{
    Users = new List<ImportUser>
    {
        new ImportUser
        {
            UserIdentifier = "user_identifier2",
            DisplayName = "display_name6",
            AccountType = AccountType.LocalUser,
            AccountStatus = AccountStatus.Active,
            NotifyOnShare = true,
        },
    },
    DryRun = true,
    DeleteUnspecifiedUsers = false,
};

try
{
    ApiResponse<ImportUsersResponse> result = await usersController.ImportUsersAsync(body);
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


# Reset User Password

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Resets the password of a user account. Administrators can reset password on behalf of a user.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `USER_ADMINISTRATION` (**Can manage users**) privilege is required.

#### Endpoint URL

```csharp
ResetUserPasswordAsync(
    Models.ResetUserPasswordRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ResetUserPasswordRequest`](../../doc/models/reset-user-password-request.md) | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
ResetUserPasswordRequest body = new ResetUserPasswordRequest
{
    NewPassword = "new_password2",
    UserIdentifier = "user_identifier2",
};

try
{
    await usersController.ResetUserPasswordAsync(body);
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


# Search Users

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Gets a list of users available on the ThoughtSpot system.

To get details of a specific user, specify the user GUID or name. You can also filter the API response based on groups, Org ID, user visibility, account status, user type, and user preference settings and favorites.

Available to all users. Users with `ADMINISTRATION` (**Can administer ThoughtSpot**) privileges can view all users properties. If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `USER_ADMINISTRATION` (**Can manage users**) privilege is required.

**NOTE**: If the API returns an empty list, consider increasing the value of the `record_size` parameter. To search across all available users, set `record_size` to `-1`.

#### Endpoint URL

```csharp
SearchUsersAsync(
    Models.SearchUsersRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchUsersRequest`](../../doc/models/search-users-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [List<Models.User>](../../doc/models/user.md).

## Example Usage

```csharp
SearchUsersRequest body = new SearchUsersRequest
{
    RecordOffset = 0,
    RecordSize = 10,
    IncludeFavoriteMetadata = false,
    IncludeVariableValues = false,
};

try
{
    ApiResponse<List<User>> result = await usersController.SearchUsersAsync(body);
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


# Update User

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Updates the properties of a user object.

You can modify user properties such as username, email, and share notification settings. You can also assign new groups and Orgs, remove the user from a group or Org, reset password, and modify user preferences.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `USER_ADMINISTRATION` (**Can manage users**) privilege is required.

#### Endpoint URL

```csharp
UpdateUserAsync(
    string userIdentifier,
    Models.UpdateUserRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userIdentifier` | `string` | Template, Required | GUID / name of the user |
| `body` | [`UpdateUserRequest`](../../doc/models/update-user-request.md) | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
string userIdentifier = "user_identifier6";
UpdateUserRequest body = new UpdateUserRequest
{
    Operation = Operation5.Replace,
};

try
{
    await usersController.UpdateUserAsync(
        userIdentifier,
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

