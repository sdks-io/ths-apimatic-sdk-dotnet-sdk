# Data

```csharp
DataController dataController = client.DataController;
```

## Class Name

`DataController`

## Methods

* [Fetch Answer Data](../../doc/controllers/data.md#fetch-answer-data)
* [Fetch Liveboard Data](../../doc/controllers/data.md#fetch-liveboard-data)
* [Search Data](../../doc/controllers/data.md#search-data)


# Fetch Answer Data

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Fetches data from a saved Answer.

Requires at least view access to the saved Answer.

The `record_size` attribute determines the number of records to retrieve in an API call. For more information about pagination, record size, and maximum row limit, see [Pagination and record size settings](https://developers.thoughtspot.com/docs/fetch-data-and-report-apis#_pagination_settings_for_data_and_report_apis).

#### Endpoint URL

```csharp
FetchAnswerDataAsync(
    Models.FetchAnswerDataRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`FetchAnswerDataRequest`](../../doc/models/fetch-answer-data-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AnswerDataResponse](../../doc/models/answer-data-response.md).

## Example Usage

```csharp
FetchAnswerDataRequest body = new FetchAnswerDataRequest
{
    MetadataIdentifier = "metadata_identifier2",
    DataFormat = DataFormat.Compact,
    RecordOffset = 0,
    RecordSize = 10,
};

try
{
    ApiResponse<AnswerDataResponse> result = await dataController.FetchAnswerDataAsync(body);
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


# Fetch Liveboard Data

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Gets data from a Liveboard object and its visualization.

Requires at least view access to the Liveboard.

#### Usage guidelines

In the request body, specify the GUID or name of the Liveboard. To get data for specific visualizations, add the GUIDs or names of the visualizations in the API request.

To include unsaved changes in the report, pass the `transient_pinboard_content` script generated from the `getExportRequestForCurrentPinboard` method in the Visual Embed SDK. Upon successful execution, the API returns the report with unsaved changes. If the new Liveboard experience mode, the transient content includes ad hoc changes to visualizations such as sorting, toggling of legends, and data drill down.

For more information, and see [Liveboard data API](https://developers.thoughtspot.com/docs/fetch-data-and-report-apis#_fetch_liveboard_data_api).

#### Endpoint URL

```csharp
FetchLiveboardDataAsync(
    Models.FetchLiveboardDataRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`FetchLiveboardDataRequest`](../../doc/models/fetch-liveboard-data-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.LiveboardDataResponse](../../doc/models/liveboard-data-response.md).

## Example Usage

```csharp
FetchLiveboardDataRequest body = new FetchLiveboardDataRequest
{
    MetadataIdentifier = "metadata_identifier2",
    DataFormat = DataFormat.Compact,
    RecordOffset = 0,
    RecordSize = 10,
};

try
{
    ApiResponse<LiveboardDataResponse> result = await dataController.FetchLiveboardDataAsync(body);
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


# Search Data

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Generates an Answer from a given data source.

Requires at least view access to the data source object (Worksheet or View).

#### Usage guidelines

To search data, specify the data source GUID in `logical_table_identifier`. The data source can be a Worksheet, View, Table, or SQL view.

Pass search tokens in the `query_string` attribute in the API request as shown in the following example:

```
{
  "query_string": "[sales] by [store]",
  "logical_table_identifier": "cd252e5c-b552-49a8-821d-3eadaa049cca",
}
```

For more information about the `query_string` format and data source attribute, see [Search data API](https://developers.thoughtspot.com/docs/fetch-data-and-report-apis#_search_data_api).

The `record_size` attribute determines the number of records to retrieve in an API call. For more information about pagination, record size, and maximum row limit, see [Pagination and record size settings](https://developers.thoughtspot.com/docs/fetch-data-and-report-apis#_pagination_settings_for_data_and_report_api).

#### Endpoint URL

```csharp
SearchDataAsync(
    Models.SearchDataRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchDataRequest`](../../doc/models/search-data-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.SearchDataResponse](../../doc/models/search-data-response.md).

## Example Usage

```csharp
SearchDataRequest body = new SearchDataRequest
{
    QueryString = "query_string8",
    LogicalTableIdentifier = "logical_table_identifier0",
    DataFormat = DataFormat.Compact,
    RecordOffset = 0,
    RecordSize = 10,
};

try
{
    ApiResponse<SearchDataResponse> result = await dataController.SearchDataAsync(body);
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

