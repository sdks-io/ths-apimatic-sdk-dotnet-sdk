# DBT

```csharp
DbtController dbtController = client.DbtController;
```

## Class Name

`DbtController`

## Methods

* [Dbt Connection](../../doc/controllers/dbt.md#dbt-connection)
* [Dbt Generate Sync Tml](../../doc/controllers/dbt.md#dbt-generate-sync-tml)
* [Dbt Generate Tml](../../doc/controllers/dbt.md#dbt-generate-tml)
* [Dbt Search](../../doc/controllers/dbt.md#dbt-search)
* [Delete Dbt Connection](../../doc/controllers/dbt.md#delete-dbt-connection)
* [Update Dbt Connection](../../doc/controllers/dbt.md#update-dbt-connection)


# Dbt Connection

<span class="since-beta-tag">Version: 9.9.0.cl or later</span>

Creates a DBT connection object in ThoughtSpot.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege or `DATAMANAGEMENT` (**Can manage data**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the following Data control privileges may be required:

- `CAN_MANAGE_CUSTOM_CALENDAR`(**Can manage custom calendars**)
- `CAN_CREATE_OR_EDIT_CONNECTIONS` (**Can create/edit Connections**)
- `CAN_MANAGE_WORKSHEET_VIEWS_TABLES` (**Can manage data models**)

#### About create DBT connection

DBT connection in ThoughtSpot is used by the user to define DBT credentials for cloud . The API needs  embrace connection, embrace database name, DBT url, import type, DBT account identifier, DBT project identifier, DBT access token and environment details (or) embrace connection, embrace database name, import type, file_content to create a connection object. To know more about DBT, see ThoughtSpot Product Documentation.

#### Endpoint URL

```csharp
DbtConnectionAsync(
    string connectionName,
    string databaseName,
    Models.ImportType? importType = Models.ImportType.DbtCloud,
    string accessToken = null,
    string dbtUrl = null,
    string accountId = null,
    string projectId = null,
    string dbtEnvId = null,
    string projectName = null,
    FileStreamInfo fileContent = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `connectionName` | `string` | Form, Required | Name of the connection. |
| `databaseName` | `string` | Form, Required | Name of the Database. |
| `importType` | [`ImportType?`](../../doc/models/import-type.md) | Form, Optional | Mention type of Import<br><br>**Default**: `ImportType.DBT_CLOUD` |
| `accessToken` | `string` | Form, Optional | Access token is mandatory when Import_Type is DBT_CLOUD. |
| `dbtUrl` | `string` | Form, Optional | DBT URL is mandatory when Import_Type is DBT_CLOUD. |
| `accountId` | `string` | Form, Optional | Account ID is mandatory when Import_Type is DBT_CLOUD |
| `projectId` | `string` | Form, Optional | Project ID is mandatory when Import_Type is DBT_CLOUD |
| `dbtEnvId` | `string` | Form, Optional | DBT Environment ID" |
| `projectName` | `string` | Form, Optional | Name of the project |
| `fileContent` | `FileStreamInfo` | Form, Optional | Upload DBT Manifest and Catalog artifact files as a ZIP file. This field is Mandatory when Import Type is 'ZIP_FILE' |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type object.

## Example Usage

```csharp
string connectionName = "connection_name6";
string databaseName = "database_name8";
ImportType? importType = ImportType.DbtCloud;
try
{
    ApiResponse<object> result = await dbtController.DbtConnectionAsync(
        connectionName,
        databaseName,
        importType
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


# Dbt Generate Sync Tml

<span class="since-beta-tag">Version: 9.9.0.cl or later</span>

Resynchronize the existing list of models, tables, worksheet tml’s and import them to Thoughtspot based on the DBT connection object.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege or `DATAMANAGEMENT` (**Can manage data**) privilege, along with an existing DBT connection.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the following data control privileges may be required:

- `CAN_MANAGE_CUSTOM_CALENDAR`(**Can manage custom calendars**)
- `CAN_CREATE_OR_EDIT_CONNECTIONS` (**Can create/edit Connections**)
- `CAN_MANAGE_WORKSHEET_VIEWS_TABLES` (**Can manage data models**)

#### Endpoint URL

```csharp
DbtGenerateSyncTmlAsync(
    string dbtConnectionIdentifier,
    FileStreamInfo fileContent = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `dbtConnectionIdentifier` | `string` | Form, Required | Unique ID of the DBT connection. |
| `fileContent` | `FileStreamInfo` | Form, Optional | Upload DBT Manifest and Catalog artifact files as a ZIP file. This field is mandatory if the connection was created with import_type ‘ZIP_FILE’ |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type object.

## Example Usage

```csharp
string dbtConnectionIdentifier = "dbt_connection_identifier6";
try
{
    ApiResponse<object> result = await dbtController.DbtGenerateSyncTmlAsync(dbtConnectionIdentifier);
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


# Dbt Generate Tml

<span class="since-beta-tag">Version: 9.9.0.cl or later</span>

Generate required table and worksheet and import them.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege or `DATAMANAGEMENT` (**Can manage data**) privilege, along with an existing DBT connection.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the following data control privileges may be required:

- `CAN_MANAGE_CUSTOM_CALENDAR`(**Can manage custom calendars**)
- `CAN_CREATE_OR_EDIT_CONNECTIONS` (**Can create/edit Connections**)
- `CAN_MANAGE_WORKSHEET_VIEWS_TABLES` (**Can manage data models**)

#### About generate TML

Models and Worksheets to be imported can be selected by the user as part of the API.

#### Endpoint URL

```csharp
DbtGenerateTmlAsync(
    string dbtConnectionIdentifier,
    string modelTables,
    Models.ImportWorksheets importWorksheets,
    string worksheets = null,
    FileStreamInfo fileContent = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `dbtConnectionIdentifier` | `string` | Form, Required | Unique ID of the DBT connection. |
| `modelTables` | `string` | Form, Required | List of Models and their respective Tables<br>Example: '[{"model_name": "model_name", "tables": ["table_name"]}]' |
| `importWorksheets` | [`ImportWorksheets`](../../doc/models/import-worksheets.md) | Form, Required | Mention the worksheet tmls to import |
| `worksheets` | `string` | Form, Optional | List of worksheets is mandatory when import_Worksheets is type SELECTED<br>Example: ["worksheet_name"] |
| `fileContent` | `FileStreamInfo` | Form, Optional | Upload DBT Manifest and Catalog artifact files as a ZIP file. This field is mandatory if the connection was created with import_type ‘ZIP_FILE’ |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type object.

## Example Usage

```csharp
string dbtConnectionIdentifier = "dbt_connection_identifier6";
string modelTables = "model_tables8";
ImportWorksheets importWorksheets = ImportWorksheets.Selected;
try
{
    ApiResponse<object> result = await dbtController.DbtGenerateTmlAsync(
        dbtConnectionIdentifier,
        modelTables,
        importWorksheets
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


# Dbt Search

<span class="since-beta-tag">Version: 9.9.0.cl or later</span>

Gets a list of DBT connection objects by user and organization, available on the ThoughtSpot system.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege or `DATAMANAGEMENT` (**Can manage data**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the following Data control privileges may be required:

- `CAN_MANAGE_CUSTOM_CALENDAR`(**Can manage custom calendars**)
- `CAN_CREATE_OR_EDIT_CONNECTIONS` (**Can create/edit Connections**)
- `CAN_MANAGE_WORKSHEET_VIEWS_TABLES` (**Can manage data models**)

#### About search DBT connection

To get details of a specific DBT connection identifier, database connection identifier, database connection name, database name, project name, project identifier, environment identifier , import type and author.

#### Endpoint URL

```csharp
DbtSearchAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [List<Models.DbtSearchResponse>](../../doc/models/dbt-search-response.md).

## Example Usage

```csharp
try
{
    ApiResponse<List<DbtSearchResponse>> result = await dbtController.DbtSearchAsync();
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


# Delete Dbt Connection

<span class="since-beta-tag">Version: 9.9.0.cl or later</span>

Removes the specified DBT connection object from the ThoughtSpot system.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) or `DATAMANAGEMENT` (**Can manage data ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the following Data control privileges may be required:

- `CAN_MANAGE_CUSTOM_CALENDAR`(**Can manage custom calendars**)
- `CAN_CREATE_OR_EDIT_CONNECTIONS` (**Can create/edit Connections**)
- `CAN_MANAGE_WORKSHEET_VIEWS_TABLES` (**Can manage data models**)

#### Endpoint URL

```csharp
DeleteDbtConnectionAsync(
    string dbtConnectionIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `dbtConnectionIdentifier` | `string` | Template, Required | Unique ID of the DBT Connection. |

## Response Type

`Task`

## Example Usage

```csharp
string dbtConnectionIdentifier = "dbt_connection_identifier6";
try
{
    await dbtController.DeleteDbtConnectionAsync(dbtConnectionIdentifier);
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


# Update Dbt Connection

<span class="since-beta-tag">Version: 9.9.0.cl or later</span>

Updates a DBT connection object.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege or `DATAMANAGEMENT` (**Can manage data ThoughtSpot**) privilege, along with an existing DBT connection.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the following data control privileges may be required:

- `CAN_MANAGE_CUSTOM_CALENDAR`(**Can manage custom calendars**)
- `CAN_CREATE_OR_EDIT_CONNECTIONS` (**Can create/edit Connections**)
- `CAN_MANAGE_WORKSHEET_VIEWS_TABLES` (**Can manage data models**)

#### About update DBT connection

You can modify DBT connection object properties such as embrace connection name, embrace database name, import type, account identifier, access token, project identifier and environment (or) embrace connection, embrace database name, import type, file_content settings.

#### Endpoint URL

```csharp
UpdateDbtConnectionAsync(
    string dbtConnectionIdentifier,
    string connectionName = null,
    string databaseName = null,
    Models.ImportType? importType = Models.ImportType.DbtCloud,
    string accessToken = null,
    string dbtUrl = null,
    string accountId = null,
    string projectId = null,
    string dbtEnvId = null,
    string projectName = null,
    FileStreamInfo fileContent = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `dbtConnectionIdentifier` | `string` | Form, Required | Unique ID of the DBT Connection. |
| `connectionName` | `string` | Form, Optional | Name of the connection. |
| `databaseName` | `string` | Form, Optional | Name of the Database. |
| `importType` | [`ImportType?`](../../doc/models/import-type.md) | Form, Optional | Mention type of Import<br><br>**Default**: `ImportType.DBT_CLOUD` |
| `accessToken` | `string` | Form, Optional | Access token is mandatory when Import_Type is DBT_CLOUD. |
| `dbtUrl` | `string` | Form, Optional | DBT URL is mandatory when Import_Type is DBT_CLOUD. |
| `accountId` | `string` | Form, Optional | Account ID is mandatory when Import_Type is DBT_CLOUD |
| `projectId` | `string` | Form, Optional | Project ID is mandatory when Import_Type is DBT_CLOUD |
| `dbtEnvId` | `string` | Form, Optional | DBT Environment ID" |
| `projectName` | `string` | Form, Optional | Name of the project |
| `fileContent` | `FileStreamInfo` | Form, Optional | Upload DBT Manifest and Catalog artifact files as a ZIP file. This field is Mandatory when Import Type is 'ZIP_FILE' |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type object.

## Example Usage

```csharp
string dbtConnectionIdentifier = "dbt_connection_identifier6";
ImportType? importType = ImportType.DbtCloud;
try
{
    ApiResponse<object> result = await dbtController.UpdateDbtConnectionAsync(
        dbtConnectionIdentifier,
        null,
        null,
        importType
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

