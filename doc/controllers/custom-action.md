# Custom Action

```csharp
CustomActionController customActionController = client.CustomActionController;
```

## Class Name

`CustomActionController`

## Methods

* [Create Custom Action](../../doc/controllers/custom-action.md#create-custom-action)
* [Delete Custom Action](../../doc/controllers/custom-action.md#delete-custom-action)
* [Search Custom Actions](../../doc/controllers/custom-action.md#search-custom-actions)
* [Update Custom Action](../../doc/controllers/custom-action.md#update-custom-action)


# Create Custom Action

<span class="since-beta-tag">Version: 9.6.0.cl or later</span>

Creates a custom action that appears as a menu action on a saved Answer or Liveboard visualization.

Requires `DEVELOPER` (**Has Developer privilege**) or `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `DEVELOPER` (**Has developer privilege**) privilege is required.

#### Usage Guidelines

The API lets you create the following types of custom actions:

* URL-based action  
  Allows pushing data to an external URL.
* Callback action  
  Triggers a callback to the host application and initiates a response payload on an embedded ThoughtSpot instance.

By default, custom actions are visible to only administrator or developer users. To make a custom action available to other users, and specify the groups in `group_identifiers`.

By default, the custom action is set as a _global_ action on all visualizations and saved Answers. To assign a custom action to specific Liveboard visualization, saved Answer, or Worksheet, set `visibility` to `false` in `default_action_config` property and specify the GUID or name of the object in `associate_metadata`.

For more information, see [Custom actions](https://developers.thoughtspot.com/docs/custom-action-intro).

#### Endpoint URL

```csharp
CreateCustomActionAsync(
    Models.CreateCustomActionRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateCustomActionRequest`](../../doc/models/create-custom-action-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ResponseCustomAction](../../doc/models/response-custom-action.md).

## Example Usage

```csharp
CreateCustomActionRequest body = new CreateCustomActionRequest
{
    Name = "name6",
    ActionDetails = new ActionDetailsInputCreate
    {
    },
};

try
{
    ApiResponse<ResponseCustomAction> result = await customActionController.CreateCustomActionAsync(body);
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

## Example Response *(as JSON)*

```json
{
  "action_details": {
    "CALLBACK": {
      "reference": "customaction"
    }
  },
  "default_action_config": {
    "visibility": true
  },
  "id": "3d3cad0f-e57b-4faa-8e24-da596c727ee0",
  "metadata_association": [],
  "name": "customactionsample",
  "user_groups": []
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Delete Custom Action

<span class="since-beta-tag">Version: 9.6.0.cl or later</span>

Removes the custom action specified in the API request.

Requires `DEVELOPER` (**Has Developer privilege**) or `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `DEVELOPER` (**Has developer privilege**) privilege is required.

#### Endpoint URL

```csharp
DeleteCustomActionAsync(
    string customActionIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customActionIdentifier` | `string` | Template, Required | Unique ID or name of the custom action. |

## Response Type

`Task`

## Example Usage

```csharp
string customActionIdentifier = "custom_action_identifier6";
try
{
    await customActionController.DeleteCustomActionAsync(customActionIdentifier);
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


# Search Custom Actions

<span class="since-beta-tag">Version: 9.6.0.cl or later</span>

Gets custom actions configured on the cluster.

Requires `DEVELOPER` (**Has Developer privilege**) or `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `DEVELOPER` (**Has developer privilege**) privilege is required.

#### Endpoint URL

```csharp
SearchCustomActionsAsync(
    Models.SearchCustomActionsRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchCustomActionsRequest`](../../doc/models/search-custom-actions-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [List<Models.ResponseCustomAction>](../../doc/models/response-custom-action.md).

## Example Usage

```csharp
SearchCustomActionsRequest body = new SearchCustomActionsRequest
{
    IncludeGroupAssociations = false,
    IncludeMetadataAssociations = false,
};

try
{
    ApiResponse<List<ResponseCustomAction>> result = await customActionController.SearchCustomActionsAsync(body);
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

## Example Response *(as JSON)*

```json
[
  {
    "action_details": {
      "CALLBACK": {
        "reference": "LEDE"
      }
    },
    "default_action_config": {
      "visibility": true
    },
    "id": "c59262df-cf9e-4947-96fa-52d494688797",
    "name": "LEDE"
  }
]
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Update Custom Action

<span class="since-beta-tag">Version: 9.6.0.cl or later</span>

Updates a custom action.

Requires `DEVELOPER` (**Has Developer privilege**) or `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `DEVELOPER` (**Has developer privilege**) privilege is required.

#### Usage Guidelines

The API allows you to modify the following properties:

* Name of the custom action
* Action availability to groups
* Association to metadata objects
* Authentication settings for a URL-based action

For more information, see [Custom actions](https://developers.thoughtspot.com/docs/custom-action-intro).

#### Endpoint URL

```csharp
UpdateCustomActionAsync(
    string customActionIdentifier,
    Models.UpdateCustomActionRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customActionIdentifier` | `string` | Template, Required | Unique ID or name of the custom action. |
| `body` | [`UpdateCustomActionRequest`](../../doc/models/update-custom-action-request.md) | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
string customActionIdentifier = "custom_action_identifier6";
UpdateCustomActionRequest body = new UpdateCustomActionRequest
{
    Operation = Operation4.Add,
};

try
{
    await customActionController.UpdateCustomActionAsync(
        customActionIdentifier,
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

