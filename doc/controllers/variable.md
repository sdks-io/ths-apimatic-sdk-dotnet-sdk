# Variable

```csharp
VariableController variableController = client.VariableController;
```

## Class Name

`VariableController`

## Methods

* [Create Variable](../../doc/controllers/variable.md#create-variable)
* [Delete Variable](../../doc/controllers/variable.md#delete-variable)
* [Delete Variables](../../doc/controllers/variable.md#delete-variables)
* [Put Variable Values](../../doc/controllers/variable.md#put-variable-values)
* [Search Variables](../../doc/controllers/variable.md#search-variables)
* [Update Variable](../../doc/controllers/variable.md#update-variable)
* [Update Variable Values](../../doc/controllers/variable.md#update-variable-values)


# Create Variable

Create a variable which can be used for parameterizing metadata objects <br/> <span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.14.0.cl or later</span>

Allows creating a variable which can be used for parameterizing metadata objects in ThoughtSpot.

Requires ADMINISTRATION role and TENANT scope.
The CAN_MANAGE_VARIABLES permission allows you to manage Formula Variables in the current organization scope.

The API endpoint supports the following types of variables:

* CONNECTION_PROPERTY - For connection properties
* TABLE_MAPPING - For table mappings
* CONNECTION_PROPERTY_PER_PRINCIPAL - For connection properties per principal. In order to use this please contact support to enable this.
* FORMULA_VARIABLE - For Formula variables, introduced in 10.15.0.cl

When creating a variable, you need to specify:

* The variable type
* A unique name for the variable
* Whether the variable contains sensitive values (defaults to false)
* The data type of the variable, only specify for formula variables (defaults to null)

The operation will fail if:

* The user lacks required permissions
* The variable name already exists
* The variable type is invalid

#### Endpoint URL

```csharp
CreateVariableAsync(
    Models.CreateVariableRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateVariableRequest`](../../doc/models/create-variable-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.Variable](../../doc/models/variable.md).

## Example Usage

```csharp
CreateVariableRequest body = new CreateVariableRequest
{
    Type = Type9.UserProperty,
    Name = "name6",
    IsSensitive = false,
};

try
{
    ApiResponse<Variable> result = await variableController.CreateVariableAsync(body);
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


# Delete Variable

Delete a variable <br/> <span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.14.0.cl or later</span>

Allows deleting a variable from ThoughtSpot.

Requires ADMINISTRATION role and TENANT scope.
The CAN_MANAGE_VARIABLES permission allows you to manage Formula Variables in the current organization scope.

The API endpoint requires:

* The variable identifier (ID or name)

The operation will fail if:

* The user lacks required permissions
* The variable doesn't exist
* The variable is being used by other objects

#### Endpoint URL

```csharp
DeleteVariableAsync(
    string identifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `identifier` | `string` | Template, Required | Unique id or name of the variable |

## Response Type

`Task`

## Example Usage

```csharp
string identifier = "identifier2";
try
{
    await variableController.DeleteVariableAsync(identifier);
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


# Delete Variables

Delete variable(s) <br/> <span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 26.4.0.cl or later</span>

#### Endpoint URL

```csharp
DeleteVariablesAsync(
    Models.DeleteVariablesRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`DeleteVariablesRequest`](../../doc/models/delete-variables-request.md) | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
DeleteVariablesRequest body = new DeleteVariablesRequest
{
    Identifiers = new List<string>
    {
        "identifiers2",
        "identifiers3",
    },
};

try
{
    await variableController.DeleteVariablesAsync(body);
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


# Put Variable Values

Update values for a variable <br/> <span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 26.4.0.cl or later</span>

#### Endpoint URL

```csharp
PutVariableValuesAsync(
    string identifier,
    Models.PutVariableValuesRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `identifier` | `string` | Template, Required | Unique ID or name of the variable |
| `body` | [`PutVariableValuesRequest`](../../doc/models/put-variable-values-request.md) | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
string identifier = "identifier2";
PutVariableValuesRequest body = new PutVariableValuesRequest
{
    VariableAssignment = new List<VariablePutAssignmentInput>
    {
        new VariablePutAssignmentInput
        {
            AssignedValues = new List<string>
            {
                "assigned_values1",
                "assigned_values0",
                "assigned_values9",
            },
        },
    },
};

try
{
    await variableController.PutVariableValuesAsync(
        identifier,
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


# Search Variables

Search variables <br/> <span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.14.0.cl or later</span>

Allows searching for variables in ThoughtSpot.

Requires ADMINISTRATION role.
The CAN_MANAGE_VARIABLES permission allows you to manage Formula Variables in the current organization scope.

The API endpoint supports searching variables by:

* Variable identifier (ID or name)
* Variable type
* Name pattern (case-insensitive, supports % for wildcard)

The search results can be formatted in three ways:

* METADATA - Returns only variable metadata (default)
* METADATA_AND_VALUES - Returns variable metadata and values

The values can be filtered by scope:

* org_identifier
* principal_identifier
* model_identifier

#### Endpoint URL

```csharp
SearchVariablesAsync(
    Models.SearchVariablesRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchVariablesRequest`](../../doc/models/search-variables-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [List<Models.Variable>](../../doc/models/variable.md).

## Example Usage

```csharp
SearchVariablesRequest body = new SearchVariablesRequest
{
    RecordOffset = 0,
    RecordSize = 10,
    ResponseContent = ResponseContent.Metadata,
};

try
{
    ApiResponse<List<Variable>> result = await variableController.SearchVariablesAsync(body);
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


# Update Variable

Update a variable's name <br/> <span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.14.0.cl or later</span>

Allows updating a variable's name in ThoughtSpot.

Requires ADMINISTRATION role and TENANT scope.
The CAN_MANAGE_VARIABLES permission allows you to manage Formula Variables in the current organization scope.

The API endpoint allows updating:

* The variable name

#### Endpoint URL

```csharp
UpdateVariableAsync(
    string identifier,
    Models.UpdateVariableRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `identifier` | `string` | Template, Required | Unique id or name of the variable to update. |
| `body` | [`UpdateVariableRequest`](../../doc/models/update-variable-request.md) | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
string identifier = "identifier2";
UpdateVariableRequest body = new UpdateVariableRequest
{
    Name = "name6",
};

try
{
    await variableController.UpdateVariableAsync(
        identifier,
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


# Update Variable Values

Update values for multiple variables <br/> <span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.14.0.cl or later</span>

Allows updating values for multiple variables in ThoughtSpot.

Requires ADMINISTRATION role.
The CAN_MANAGE_VARIABLES permission allows you to manage Formula Variables in the current organization scope.

The API endpoint allows:

* Adding new values to variables
* Replacing existing values
* Deleting values from variables

When updating variable values, you need to specify:

* The variable identifiers
* The values to add/replace/remove for each variable
* The operation to perform (ADD, REPLACE, REMOVE, RESET)

Behaviour based on operation type:

* ADD - Adds values to the variable if this is a list type variable, else same as replace.
* REPLACE - Replaces all values of a given set of constraints with the current set of values.
* REMOVE - Removes any values which match the set of conditions of the variables if this is a list type variable, else clears value.
* RESET - Removes all constrains for a given variable, scope is ignored

#### Endpoint URL

```csharp
UpdateVariableValuesAsync(
    Models.UpdateVariableValuesRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateVariableValuesRequest`](../../doc/models/update-variable-values-request.md) | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
UpdateVariableValuesRequest body = new UpdateVariableValuesRequest
{
    VariableAssignment = new List<VariableUpdateAssignmentInput>
    {
        new VariableUpdateAssignmentInput
        {
            VariableIdentifier = "variable_identifier8",
            VariableValues = new List<string>
            {
                "variable_values3",
            },
            Operation = Operation2.Replace,
        },
    },
    VariableValueScope = new List<VariableUpdateScopeInput>
    {
        new VariableUpdateScopeInput
        {
            OrgIdentifier = "org_identifier4",
        },
    },
};

try
{
    await variableController.UpdateVariableValuesAsync(body);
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

