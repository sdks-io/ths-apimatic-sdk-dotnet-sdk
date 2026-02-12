# Orgs

```csharp
OrgsController orgsController = client.OrgsController;
```

## Class Name

`OrgsController`

## Methods

* [Create Org](../../doc/controllers/orgs.md#create-org)
* [Delete Org](../../doc/controllers/orgs.md#delete-org)
* [Search Orgs](../../doc/controllers/orgs.md#search-orgs)
* [Update Org](../../doc/controllers/orgs.md#update-org)


# Create Org

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Creates an Org object.

To use this API, the [Orgs](https://docs.thoughtspot.com/cloud/latest/orgs-overview) feature must be enabled in your cluster.

Requires cluster administration (**Can administer Org**) privileges.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `ORG_ADMINISTRATION` (**Can manage Orgs**) privilege is required.

#### Endpoint URL

```csharp
CreateOrgAsync(
    Models.CreateOrgRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateOrgRequest`](../../doc/models/create-org-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.OrgResponse](../../doc/models/org-response.md).

## Example Usage

```csharp
CreateOrgRequest body = new CreateOrgRequest
{
    Name = "name6",
};

try
{
    ApiResponse<OrgResponse> result = await orgsController.CreateOrgAsync(body);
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
  "id": 1980035173,
  "name": "test_org",
  "status": "ACTIVE",
  "description": "test_org",
  "visibility": "SHOW"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Delete Org

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Deletes an Org object from the ThoughtSpot system.

Requires cluster administration (**Can administer Org**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `ORG_ADMINISTRATION` (**Can manage Orgs**) privilege is required.

When you delete an Org, all its users and objects created in that Org context are removed. However, if the users in the deleted Org also exists in other Orgs, they are removed only from the deleted Org.

#### Endpoint URL

```csharp
DeleteOrgAsync(
    string orgIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orgIdentifier` | `string` | Template, Required | ID or name of the Org |

## Response Type

`Task`

## Example Usage

```csharp
string orgIdentifier = "org_identifier2";
try
{
    await orgsController.DeleteOrgAsync(orgIdentifier);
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


# Search Orgs

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Gets a list of Orgs configured on the ThoughtSpot system. To get details of a specific Org, specify the Org ID or name. You can also pass parameters such as status, visibility, and user identifiers to get a specific list of Orgs.

Requires cluster administration (**Can administer Org**) privileges.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `ORG_ADMINISTRATION` (**Can manage Orgs**) privilege is required.

#### Endpoint URL

```csharp
SearchOrgsAsync(
    Models.SearchOrgsRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchOrgsRequest`](../../doc/models/search-orgs-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [List<Models.OrgResponse>](../../doc/models/org-response.md).

## Example Usage

```csharp
SearchOrgsRequest body = new SearchOrgsRequest
{
};

try
{
    ApiResponse<List<OrgResponse>> result = await orgsController.SearchOrgsAsync(body);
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
    "id": 0,
    "name": "Primary",
    "status": "ACTIVE",
    "description": "Primary Org",
    "visibility": "SHOW"
  },
  {
    "id": 583464508,
    "name": "test_org",
    "status": "ACTIVE",
    "description": "test_org",
    "visibility": "SHOW"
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


# Update Org

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Updates an Org object. You can modify Org properties such as name, description, and user associations.

Requires cluster administration (**Can administer Org**) privileges.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `ORG_ADMINISTRATION` (**Can manage Orgs**) privilege is required.

#### Endpoint URL

```csharp
UpdateOrgAsync(
    string orgIdentifier,
    Models.UpdateOrgRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orgIdentifier` | `string` | Template, Required | ID or name of the Org |
| `body` | [`UpdateOrgRequest`](../../doc/models/update-org-request.md) | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
string orgIdentifier = "org_identifier2";
UpdateOrgRequest body = new UpdateOrgRequest
{
    Operation = Operation6.Add,
};

try
{
    await orgsController.UpdateOrgAsync(
        orgIdentifier,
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

