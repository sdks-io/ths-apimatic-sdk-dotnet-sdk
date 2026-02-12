# Custom Calendars

```csharp
CustomCalendarsController customCalendarsController = client.CustomCalendarsController;
```

## Class Name

`CustomCalendarsController`

## Methods

* [Create Calendar](../../doc/controllers/custom-calendars.md#create-calendar)
* [Delete Calendar](../../doc/controllers/custom-calendars.md#delete-calendar)
* [Generate CSV](../../doc/controllers/custom-calendars.md#generate-csv)
* [Search Calendars](../../doc/controllers/custom-calendars.md#search-calendars)
* [Update Calendar](../../doc/controllers/custom-calendars.md#update-calendar)


# Create Calendar

<span class="since-beta-tag">Version: 10.12.0.cl or later</span>

Creates a new [custom calendar](https://docs.thoughtspot.com/cloud/latest/connections-cust-cal).

Requires `DATAMANAGEMENT` (**Can manage data**) or `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your ThoughtSpot instance, the `CAN_MANAGE_CUSTOM_CALENDAR` (**Can manage custom calendars**) privilege is required.

#### Usage guidelines

You can create a custom calendar from scratch or an existing Table in ThoughtSpot. For both methods of calendar creation, the following parameters are required:

* Name of the custom calendar.
* Calendar creation method. To create a calendar from an existing table, specify the method:

- `FROM_EXISTING_TABLE` - Creates calendar from the table reference provided in the API request.
- `FROM_INPUT_PARAMS` - Creates a calendar from the parameters defined in the API request.

* Connection ID and Table name
* Database and schema name attributes:
  For most Cloud Data Warehouse (CDW) connectors, both `database_name` and `schema_name` attributes are required.  
  However, the attribute requirements are conditional and vary based on the connector type and its metadata structure. For example, for connectors such as Teradata, MySQL, SingleSore, Amazon Aurora MySQL, Amazon RDS MySQL, Oracle, and GCP_MYSQL, the `schema_name` is required, whereas the `database_name` attribute is not.
  Similarly, connectors such as ClickHouse require you to specify the `database_name` and the schema specification in such cases is optional.

**NOTE**: If you are creating a calendar from an existing table, ensure that the referenced table matches the required DDL for custom calendars. If the schema does not match, the API returns an error.

##### Calendar type

The API allows you to create the following types of calendars:

* `MONTH_OFFSET`. The default calendar type. A `MONTH_OFFSET` calendar is offset by a few months from the standard calendar months (January to December) and the year begins with the month defined in the request. For example, if the `month_offset` value is set as `April`, the calendar year begins in April.

* `4-4-5`. Each quarter in the calendar will include two 4-week months followed by one 5-week month.

* `4-5-4`. Each quarter in the calendar will include two 4-week months with a 5-week month between.

* `5-4-4`. Each quarter begins with a 5-week month, followed by two 4-week months.

To start and end the calendar on a specific date, specify the dates in the `MM/DD/YYYY` format. For `MONTH_OFFSET` calendars, ensure that the `start_date` matches the month specified in the `month_offset` attribute.

You can also set the starting day of the week and customize the prefixes for year and quarter labels.

#### Examples

To create a calendar from an existing table:

```
{
  "name": "MyCustomCalendar1",
  "table_reference": {
    "connection_identifier": "4db8ea22-2ff4-4224-b05a-26674717e468",
    "table_name": "MyCalendarTable",
    "database_name": "RETAILAPPAREL",
    "schema_name": "PUBLIC"
  },
  "creation_method": "FROM_EXISTING_TABLE",
}
```

To create a calendar from scratch:

```
{
  "name": "MyCustomCalendar1",
  "table_reference": {
    "connection_identifier": "4db8ea22-2ff4-4224-b05a-26674717e468",
    "table_name": "MyCalendarTable",
    "database_name": "RETAILAPPAREL",
    "schema_name": "PUBLIC"
  },
  "creation_method": "FROM_INPUT_PARAMS",
  "calendar_type": "MONTH_OFFSET",
  "month_offset": "April",
  "start_day_of_week": "Monday",
  "quarter_name_prefix": "Q",
  "year_name_prefix": "FY",
  "start_date": "04/01/2025",
  "end_date": "04/31/2025"
}
```

#### Endpoint URL

```csharp
CreateCalendarAsync(
    Models.CreateCalendarRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateCalendarRequest`](../../doc/models/create-calendar-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CalendarResponse](../../doc/models/calendar-response.md).

## Example Usage

```csharp
CreateCalendarRequest body = new CreateCalendarRequest
{
    Name = "name6",
    CreationMethod = CreationMethod.FromInputParams,
    TableReference = new ExternalTableInput
    {
        ConnectionIdentifier = "connection_identifier4",
        TableName = "table_name6",
    },
    CalendarType = CalendarType.MonthOffset,
    MonthOffset = MonthOffset.January,
    StartDayOfWeek = StartDayOfWeek.Sunday,
};

try
{
    ApiResponse<CalendarResponse> result = await customCalendarsController.CreateCalendarAsync(body);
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


# Delete Calendar

<span class="since-beta-tag">Version: 10.12.0.cl or later</span>

Deletes a [custom calendar](https://docs.thoughtspot.com/cloud/latest/connections-cust-cal).

Requires `DATAMANAGEMENT` (**Can manage data**) or `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your ThoughtSpot instance, the `CAN_MANAGE_CUSTOM_CALENDAR` (**Can manage custom calendars**) privilege is required.

#### Usage guidelines

To delete a custom calendar, specify the calendar ID as a path parameter in the request URL.

#### Endpoint URL

```csharp
DeleteCalendarAsync(
    string calendarIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `calendarIdentifier` | `string` | Template, Required | Unique ID or name of the Calendar. |

## Response Type

`Task`

## Example Usage

```csharp
string calendarIdentifier = "calendar_identifier2";
try
{
    await customCalendarsController.DeleteCalendarAsync(calendarIdentifier);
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


# Generate CSV

<span class="since-beta-tag">Version: 10.12.0.cl or later</span>

Exports a [custom calendar](https://docs.thoughtspot.com/cloud/latest/connections-cust-cal) in the CSV format.

Requires `DATAMANAGEMENT` (**Can manage data**) or `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your ThoughtSpot instance, the `CAN_MANAGE_CUSTOM_CALENDAR` (**Can manage custom calendars**) privilege is required.

#### Usage guidelines

Use this API to download a custom calendar in the CSV file format. In your API request, specify the following parameters.

* Start and end date of the calendar. For "month offset" calendars, the start date must match the month defined in the `month_offset` attribute.

You can also specify optional parameters such as the starting day of the week and prefixes for the quarter and year labels.

#### Endpoint URL

```csharp
GenerateCsvAsync(
    Models.GenerateCsvRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`GenerateCsvRequest`](../../doc/models/generate-csv-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type object.

## Example Usage

```csharp
GenerateCsvRequest body = new GenerateCsvRequest
{
    StartDate = "start_date0",
    EndDate = "end_date6",
    CalendarType = CalendarType.MonthOffset,
    MonthOffset = MonthOffset1.January,
    StartDayOfWeek = StartDayOfWeek.Sunday,
};

try
{
    ApiResponse<object> result = await customCalendarsController.GenerateCsvAsync(body);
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


# Search Calendars

<span class="since-beta-tag">Version: 10.12.0.cl or later</span>

Gets a list of [custom calendars](https://docs.thoughtspot.com/cloud/latest/connections-cust-cal).

Requires `DATAMANAGEMENT` (**Can manage data**) or `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your ThoughtSpot instance, the `CAN_MANAGE_CUSTOM_CALENDAR` (**Can manage custom calendars**) privilege is required.

#### Usage guidelines

By default, the API returns a list of custom calendars for all connection objects. To retrieve custom calendar details for a particular connection, specify the connection ID. You can also use other search parameters such as `name_pattern` and `sort_options` as search filters.

The `name_pattern` parameter filters and returns only those objects that match the specified pattern. Use `%` as a wildcard for pattern matching.

#### Endpoint URL

```csharp
SearchCalendarsAsync(
    Models.SearchCalendarsRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchCalendarsRequest`](../../doc/models/search-calendars-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [List<Models.CalendarResponse>](../../doc/models/calendar-response.md).

## Example Usage

```csharp
SearchCalendarsRequest body = new SearchCalendarsRequest
{
    RecordOffset = 0,
    RecordSize = 10,
};

try
{
    ApiResponse<List<CalendarResponse>> result = await customCalendarsController.SearchCalendarsAsync(body);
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


# Update Calendar

<span class="since-beta-tag">Version: 10.12.0.cl or later</span>

Updates the properties of a [custom calendar](https://docs.thoughtspot.com/cloud/latest/connections-cust-cal).

Requires `DATAMANAGEMENT` (**Can manage data**) or `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your ThoughtSpot instance, the `CAN_MANAGE_CUSTOM_CALENDAR` (**Can manage custom calendars**) privilege is required.

#### Usage guidelines

You can update the properties of a calendar using one of the following methods:

* `FROM_INPUT_PARAMS` to update the calendar properties with the values defined in the API request.
* `FROM_EXISTING_TABLE` Creates a calendar from the parameters defined in the API request.

To update a custom calendar, specify the calendar ID as a path parameter in the request URL and the following parameters in the request body:

* Connection ID and Table name
* Database and schema name attributes:
  For most Cloud Data Warehouse (CDW) connectors, both `database_name` and `schema_name` attributes are required.  
  However, the attribute requirements are conditional and vary based on the connector type and its metadata structure. For example, for connectors such as Teradata, MySQL, SingleSore, Amazon Aurora MySQL, Amazon RDS MySQL, Oracle, and GCP_MYSQL, the `schema_name` is required, whereas the `database_name` attribute is not.
  Similarly, connectors such as ClickHouse require you to specify the `database_name` and the schema specification in such cases is optional.

The API allows you to modify the calendar type, month offset value, start and end date, starting day of the week, and prefixes assigned to the year and quarter labels.

#### Examples

Update a custom calendar using an existing Table in ThoughtSpot:

```
{
  "update_method": "FROM_EXISTING_TABLE",
  "table_reference": {
    "connection_identifier": "Connection1",
    "database_name": "db1",
    "table_name": "custom_calendar_2025",
    "schame_name": "schemaVar"
  }
}
```

Update a custom calendar with the attributes defined in the API request:

```
{
  "update_method": "FROM_INPUT_PARAMS",
  "table_reference": {
    "connection_identifier": "Connection1",
    "database_name": "db1",
    "table_name": "custom_calendar_2025",
    "schame_name": "schemaVar"
  },
  "month_offset": "August",
  "start_day_of_week": "Monday",
  "start_date": "08/01/2025",
  "end_date": "07/31/2026"
}
```

#### Endpoint URL

```csharp
UpdateCalendarAsync(
    string calendarIdentifier,
    Models.UpdateCalendarRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `calendarIdentifier` | `string` | Template, Required | Unique Id or name of the calendar. |
| `body` | [`UpdateCalendarRequest`](../../doc/models/update-calendar-request.md) | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
string calendarIdentifier = "calendar_identifier2";
UpdateCalendarRequest body = new UpdateCalendarRequest
{
    TableReference = new ExternalTableInput
    {
        ConnectionIdentifier = "connection_identifier4",
        TableName = "table_name6",
    },
    UpdateMethod = UpdateMethod.FromInputParams,
    CalendarType = CalendarType.MonthOffset,
    MonthOffset = MonthOffset.January,
    StartDayOfWeek = StartDayOfWeek2.Sunday,
};

try
{
    await customCalendarsController.UpdateCalendarAsync(
        calendarIdentifier,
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

