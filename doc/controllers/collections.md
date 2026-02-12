# Collections

```csharp
CollectionsController collectionsController = client.CollectionsController;
```

## Class Name

`CollectionsController`

## Methods

* [Create Collection](../../doc/controllers/collections.md#create-collection)
* [Delete Collection](../../doc/controllers/collections.md#delete-collection)
* [Search Collections](../../doc/controllers/collections.md#search-collections)
* [Update Collection](../../doc/controllers/collections.md#update-collection)


# Create Collection

<span class="since-beta-tag">Version: 26.4.0.cl or later</span>

Creates a new collection in ThoughtSpot.

Collections allow you to organize and group related metadata objects such as Liveboards, Answers, worksheets, and other data objects. You can also create nested collections (sub-collections) to build a hierarchical structure.

#### Supported operations

The API endpoint lets you perform the following operations:

* Create a new collection
* Add metadata objects (Liveboards, Answers, Logical Tables) to the collection
* Create nested collections by adding sub-collections

#### Endpoint URL

```csharp
CreateCollectionAsync(
    Models.CreateCollectionRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateCollectionRequest`](../../doc/models/create-collection-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.Collection](../../doc/models/collection.md).

## Example Usage

```csharp
CreateCollectionRequest body = new CreateCollectionRequest
{
    Name = "name6",
};

try
{
    ApiResponse<Collection> result = await collectionsController.CreateCollectionAsync(body);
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


# Delete Collection

<span class="since-beta-tag">Version: 26.4.0.cl or later</span>

Deletes one or more collections from ThoughtSpot.

#### Delete options

* **delete_children**: When set to `true`, deletes the child objects (metadata items) within the collection that the user has access to. Objects that the user does not have permission to delete will be skipped.
* **dry_run**: When set to `true`, performs a preview of the deletion operation without actually deleting anything. The response shows what would be deleted, allowing you to review before committing the deletion.

#### Response

The response includes:

* **metadata_deleted**: List of metadata objects that were successfully deleted
* **metadata_skipped**: List of metadata objects that were skipped due to lack of permissions or other constraints

#### Endpoint URL

```csharp
DeleteCollectionAsync(
    Models.DeleteCollectionRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`DeleteCollectionRequest`](../../doc/models/delete-collection-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CollectionDeleteResponse](../../doc/models/collection-delete-response.md).

## Example Usage

```csharp
DeleteCollectionRequest body = new DeleteCollectionRequest
{
    CollectionIdentifiers = new List<string>
    {
        "collection_identifiers1",
    },
    DeleteChildren = false,
    DryRun = false,
};

try
{
    ApiResponse<CollectionDeleteResponse> result = await collectionsController.DeleteCollectionAsync(body);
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
| 404 | Resource not found. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Search Collections

<span class="since-beta-tag">Version: 26.4.0.cl or later</span>

Gets a list of collections available in ThoughtSpot.

To get details of a specific collection, specify the collection GUID or name. You can also filter the API response based on the collection name pattern, author, and other criteria.

#### Search options

* **name_pattern**: Use '%' as a wildcard character to match collection names
* **collection_identifiers**: Search for specific collections by their GUIDs or names
* **include_metadata**: When set to `true`, includes the metadata objects within each collection in the response

**NOTE**: If the API returns an empty list, consider increasing the value of the `record_size` parameter. To search across all available collections, set `record_size` to `-1`.

#### Endpoint URL

```csharp
SearchCollectionsAsync(
    Models.SearchCollectionsRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchCollectionsRequest`](../../doc/models/search-collections-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CollectionSearchResponse](../../doc/models/collection-search-response.md).

## Example Usage

```csharp
SearchCollectionsRequest body = new SearchCollectionsRequest
{
    RecordOffset = 0,
    RecordSize = 10,
    IncludeMetadata = false,
};

try
{
    ApiResponse<CollectionSearchResponse> result = await collectionsController.SearchCollectionsAsync(body);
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


# Update Collection

<span class="since-beta-tag">Version: 26.4.0.cl or later</span>

Updates an existing collection in ThoughtSpot.

#### Supported operations

This API endpoint lets you perform the following operations:

* Update collection name and description
* Change visibility settings
* Add metadata objects to the collection (operation: ADD)
* Remove metadata objects from the collection (operation: REMOVE)
* Replace all metadata objects in the collection (operation: REPLACE)

#### Operation types

* **ADD**: Adds the specified metadata objects to the existing collection without removing current items
* **REMOVE**: Removes only the specified metadata objects from the collection
* **REPLACE**: Replaces all existing metadata objects with the specified items (default behavior)

#### Endpoint URL

```csharp
UpdateCollectionAsync(
    string collectionIdentifier,
    Models.UpdateCollectionRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `collectionIdentifier` | `string` | Template, Required | Unique GUID of the collection. Note: Collection names cannot be used as<br>identifiers since duplicate names are allowed. |
| `body` | [`UpdateCollectionRequest`](../../doc/models/update-collection-request.md) | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
string collectionIdentifier = "collection_identifier8";
UpdateCollectionRequest body = new UpdateCollectionRequest
{
    Operation = Operation3.Replace,
};

try
{
    await collectionsController.UpdateCollectionAsync(
        collectionIdentifier,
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
| 404 | Resource not found. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |

