# Schedules

```csharp
SchedulesController schedulesController = client.SchedulesController;
```

## Class Name

`SchedulesController`

## Methods

* [Create Schedule](../../doc/controllers/schedules.md#create-schedule)
* [Delete Schedule](../../doc/controllers/schedules.md#delete-schedule)
* [Search Schedules](../../doc/controllers/schedules.md#search-schedules)
* [Update Schedule](../../doc/controllers/schedules.md#update-schedule)


# Create Schedule

Create schedule. <br/>  <span class="since-beta-tag">Version: 9.4.0.cl or later</span>

Creates a Liveboard schedule job.

Requires at least edit access to Liveboards. To create a schedule on behalf of another user, you need  `ADMINISTRATION` (**Can administer Org**) or `JOBSCHEDULING` (**Can schedule for others**) privilege and edit access to the Liveboard.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `JOBSCHEDULING` (**Can schedule for others**) privilege is required.

#### Usage guidelines

* The description text is mandatory.  The description text appears as **Description: <your content>** in the Liveboard schedule email notifications.
* For Liveboards with both charts and tables, schedule creation is only supported in PDF and XLS formats. Schedules created in CSV formats for such Liveboards will fail to run. If `PDF` is set as the `file_format`, enable `pdf_options` to get the correct attachment. Not doing so may cause the attachment to be rendered empty.
* To include only specific visualizations, specify the visualization GUIDs in the `visualization_identifiers` array.
* You can schedule a Liveboard job to run periodically by setting frequency parameters. You can set the schedule to run daily, weekly, monthly or every n minutes or hours. The scheduled job can also be configured to run at a specific time of the day or on specific days of the week or month. Please ensure that when setting the schedule frequency for _minute of the object_, only values that are multiples of 5 are included.
* If the `frequency` parameters are defined, you can set the time zone to a value that matches your server's time zone. For example, `US/Central`, `Etc/UTC`, `CET`. The default time zone is `America/Los_Angeles`.

For more information about Liveboard jobs, see [ThoughtSpot Product Documentation](https://docs.thoughtspot.com/cloud/latest/liveboard-schedule).

#### Endpoint URL

```csharp
CreateScheduleAsync(
    Models.CreateScheduleRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateScheduleRequest`](../../doc/models/create-schedule-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.ResponseSchedule](../../doc/models/response-schedule.md).

## Example Usage

```csharp
CreateScheduleRequest body = new CreateScheduleRequest
{
    Name = "name6",
    Description = "description4",
    MetadataType = "LIVEBOARD",
    MetadataIdentifier = "metadata_identifier2",
    TimeZone = TimeZone.EnumAmericaLosAngeles,
    RecipientDetails = new RecipientDetailsInput
    {
    },
    FileFormat = FileFormat2.Pdf,
};

try
{
    ApiResponse<ResponseSchedule> result = await schedulesController.CreateScheduleAsync(body);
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


# Delete Schedule

Deletes a scheduled job. <br/>  <span class="since-beta-tag">Version: 9.4.0.cl or later</span>

Deletes a scheduled Liveboard job.

Requires at least edit access to Liveboard or `ADMINISTRATION` (**Can administer Org**) privilege.  
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `JOBSCHEDULING` (**Can schedule for others**) privilege is required.

#### Endpoint URL

```csharp
DeleteScheduleAsync(
    string scheduleIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `scheduleIdentifier` | `string` | Template, Required | Unique ID or name of the scheduled job. |

## Response Type

`Task`

## Example Usage

```csharp
string scheduleIdentifier = "schedule_identifier0";
try
{
    await schedulesController.DeleteScheduleAsync(scheduleIdentifier);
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


# Search Schedules

Search Schedules <br/>  <span class="since-beta-tag">Version: 9.4.0.cl or later</span>

Gets a list of scheduled jobs configured for a Liveboard.

To get details of a specific scheduled job, specify the name or GUID of the scheduled job.

Requires at least view access to Liveboards.

**NOTE**: When filtering schedules by parameters other than `metadata`, set `record_size` to `-1` and `record_offset` to `0` for accurate results.

#### Endpoint URL

```csharp
SearchSchedulesAsync(
    Models.SearchSchedulesRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchSchedulesRequest`](../../doc/models/search-schedules-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [List<Models.ResponseSchedule>](../../doc/models/response-schedule.md).

## Example Usage

```csharp
SearchSchedulesRequest body = new SearchSchedulesRequest
{
};

try
{
    ApiResponse<List<ResponseSchedule>> result = await schedulesController.SearchSchedulesAsync(body);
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


# Update Schedule

Update schedule. <br/>  <span class="since-beta-tag">Version: 9.4.0.cl or later</span>

Updates a scheduled Liveboard job.

Requires at least edit access to Liveboards. To update a schedule on behalf of another user, you need `ADMINISTRATION` (**Can administer Org**) or `JOBSCHEDULING` (**Can schedule for others**) privilege and edit access to the Liveboard.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `JOBSCHEDULING` (**Can schedule for others**) privilege is required.

The API endpoint allows you to pause a scheduled job, change the status of a paused job. You can also edit the recipients list, frequency of the job, format of the file to send to the recipients in email notifications, PDF options, and time zone setting.

#### Endpoint URL

```csharp
UpdateScheduleAsync(
    string scheduleIdentifier,
    Models.UpdateScheduleRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `scheduleIdentifier` | `string` | Template, Required | Unique ID or name of the schedule. |
| `body` | [`UpdateScheduleRequest`](../../doc/models/update-schedule-request.md) | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
string scheduleIdentifier = "schedule_identifier0";
UpdateScheduleRequest body = new UpdateScheduleRequest
{
};

try
{
    await schedulesController.UpdateScheduleAsync(
        scheduleIdentifier,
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

