# Tags

```csharp
TagsController tagsController = client.TagsController;
```

## Class Name

`TagsController`

## Methods

* [Assign Tag](../../doc/controllers/tags.md#assign-tag)
* [Create Tag](../../doc/controllers/tags.md#create-tag)
* [Delete Tag](../../doc/controllers/tags.md#delete-tag)
* [Search Tags](../../doc/controllers/tags.md#search-tags)
* [Unassign Tag](../../doc/controllers/tags.md#unassign-tag)
* [Update Tag](../../doc/controllers/tags.md#update-tag)


# Assign Tag

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Assigns tags to Liveboards, Answers, Tables, and Worksheets.

Requires edit access to the metadata object.

#### Endpoint URL

```csharp
AssignTagAsync(
    Models.AssignTagRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`AssignTagRequest`](../../doc/models/assign-tag-request.md) | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
AssignTagRequest body = new AssignTagRequest
{
    Metadata = new List<TagMetadataTypeInput>
    {
        new TagMetadataTypeInput
        {
            Identifier = "identifier4",
        },
    },
    TagIdentifiers = new List<string>
    {
        "tag_identifiers8",
        "tag_identifiers9",
        "tag_identifiers0",
    },
};

try
{
    await tagsController.AssignTagAsync(body);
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


# Create Tag

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Creates a tag object.

Tags are labels that identify a metadata object. For example, you can create a tag to designate subject areas, such as sales, HR, marketing, and finance.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `TAGMANAGEMENT` (**Can manage tags**) privilege is required to create, edit, and delete tags.

#### Endpoint URL

```csharp
CreateTagAsync(
    Models.CreateTagRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateTagRequest`](../../doc/models/create-tag-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.Tag](../../doc/models/tag.md).

## Example Usage

```csharp
CreateTagRequest body = new CreateTagRequest
{
    Name = "name6",
};

try
{
    ApiResponse<Tag> result = await tagsController.CreateTagAsync(body);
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
  "name": "test5",
  "id": "6abf5aec-3485-4f83-b25f-8c55b92e2b20",
  "color": "#342323",
  "deleted": false,
  "hidden": false,
  "external": false,
  "deprecated": false,
  "creation_time_in_millis": 1685441468684,
  "modification_time_in_millis": 1685441468684,
  "author_id": "59481331-ee53-42be-a548-bd87be6ddd4a",
  "modifier_id": "59481331-ee53-42be-a548-bd87be6ddd4a",
  "owner_id": "6abf5aec-3485-4f83-b25f-8c55b92e2b20"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Delete Tag

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Deletes a tag object from the ThoughtSpot system

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `TAGMANAGEMENT` (**Can manage tags**) privilege is required to create, edit, and delete tags.

#### Endpoint URL

```csharp
DeleteTagAsync(
    string tagIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tagIdentifier` | `string` | Template, Required | Tag identifier Tag name or Tag id. |

## Response Type

`Task`

## Example Usage

```csharp
string tagIdentifier = "tag_identifier2";
try
{
    await tagsController.DeleteTagAsync(tagIdentifier);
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


# Search Tags

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Gets a list of tag objects available on the ThoughtSpot system. To get details of a specific tag object, specify the GUID or name.

Any authenticated user can search for tag objects.

#### Endpoint URL

```csharp
SearchTagsAsync(
    Models.SearchTagsRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchTagsRequest`](../../doc/models/search-tags-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [List<Models.Tag>](../../doc/models/tag.md).

## Example Usage

```csharp
SearchTagsRequest body = new SearchTagsRequest
{
};

try
{
    ApiResponse<List<Tag>> result = await tagsController.SearchTagsAsync(body);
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
    "name": "test4",
    "id": "0935bbb5-17e2-43ab-b657-da6bf347cbb4",
    "color": "#342323",
    "deleted": false,
    "hidden": false,
    "external": false,
    "deprecated": false,
    "creation_time_in_millis": 1684937524885,
    "modification_time_in_millis": 1684937524885,
    "author_id": "59481331-ee53-42be-a548-bd87be6ddd4a",
    "modifier_id": "59481331-ee53-42be-a548-bd87be6ddd4a",
    "owner_id": "0935bbb5-17e2-43ab-b657-da6bf347cbb4"
  },
  {
    "name": "test6",
    "id": "65a5c39a-daf5-4cae-975f-44283628494e",
    "color": "#342323",
    "deleted": false,
    "hidden": false,
    "external": false,
    "deprecated": false,
    "creation_time_in_millis": 1684988834183,
    "modification_time_in_millis": 1684988887888,
    "author_id": "59481331-ee53-42be-a548-bd87be6ddd4a",
    "modifier_id": "59481331-ee53-42be-a548-bd87be6ddd4a",
    "owner_id": "65a5c39a-daf5-4cae-975f-44283628494e"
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


# Unassign Tag

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Removes the tags applied to a Liveboard, Answer, Table, or Worksheet.

Requires edit access to the metadata object.

#### Endpoint URL

```csharp
UnassignTagAsync(
    Models.UnassignTagRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UnassignTagRequest`](../../doc/models/unassign-tag-request.md) | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
UnassignTagRequest body = new UnassignTagRequest
{
    Metadata = new List<TagMetadataTypeInput>
    {
        new TagMetadataTypeInput
        {
            Identifier = "identifier4",
        },
    },
    TagIdentifiers = new List<string>
    {
        "tag_identifiers8",
        "tag_identifiers9",
        "tag_identifiers0",
    },
};

try
{
    await tagsController.UnassignTagAsync(body);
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


# Update Tag

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Updates a tag object.

You can modify the `name` and `color` properties of a tag object.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `TAGMANAGEMENT` (**Can manage tags**) privilege is required to create, edit, and delete tags.

#### Endpoint URL

```csharp
UpdateTagAsync(
    string tagIdentifier,
    Models.UpdateTagRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tagIdentifier` | `string` | Template, Required | Name or Id of the tag. |
| `body` | [`UpdateTagRequest`](../../doc/models/update-tag-request.md) | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
string tagIdentifier = "tag_identifier2";
UpdateTagRequest body = new UpdateTagRequest
{
};

try
{
    await tagsController.UpdateTagAsync(
        tagIdentifier,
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

