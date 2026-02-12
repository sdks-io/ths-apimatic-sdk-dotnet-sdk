# Email Customization

```csharp
EmailCustomizationController emailCustomizationController = client.EmailCustomizationController;
```

## Class Name

`EmailCustomizationController`

## Methods

* [Create Email Customization](../../doc/controllers/email-customization.md#create-email-customization)
* [Delete Email Customization](../../doc/controllers/email-customization.md#delete-email-customization)
* [Delete Org Email Customization](../../doc/controllers/email-customization.md#delete-org-email-customization)
* [Search Email Customization](../../doc/controllers/email-customization.md#search-email-customization)
* [Update Email Customization](../../doc/controllers/email-customization.md#update-email-customization)
* [Validate Email Customization](../../doc/controllers/email-customization.md#validate-email-customization)


# Create Email Customization

<span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.10.0.cl or later</span>

Creates a customization configuration for the notification email.

#### Pre-requisites

Requires `DEVELOPER` (**has developer privilege**) or `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `DEVELOPER` (**Has developer privilege**) privilege is required.

**NOTE**:This endpoint in currently in beta. Contact ThoughtSpot support to enable this on your instance.

#### Usage guidelines

To create a custom configuration pass these parameters in your API request:

- A JSON map of configuration attributes `template_properties`. The following example shows a sample set of customization configuration:

```
{
  {
      "cta_button_bg_color": "#444DEA",
      "cta_text_font_color": "#FFFFFF",
      "primary_bg_color": "#D3DEF0",
      "logo_url": "https://storage.pardot.com/710713/1642089901EbkRibJq/TS_fullworkmark_darkmode.png",
  	  "font_family": "",
      "product_name": "ThoughtSpot",
      "footer_address": "444 Castro St, Suite 1000 Mountain View, CA 94041",
	  "footer_phone": "(800) 508-7008",
      "replacement_value_for_liveboard": "Dashboard",
      "replacement_value_for_answer": "Chart",
      "replacement_value_for_spot_iq": "AI Insights",
   	  "hide_footer_phone": false,
      "hide_footer_address": false,
      "hide_product_name": false,
      "hide_manage_notification": false,
      "hide_mobile_app_nudge": false,
      "hide_privacy_policy": false,
      "hide_ts_vocabulary_definitions": false,
      "hide_error_message": false,
      "hide_unsubscribe_link": false,
      "hide_notification_status": false,
      "hide_modify_alert": false,
      "company_website_url": "https://your-website.com/",
      "company_privacy_policy_url" : "https://link-to-privacy-policy.com/",
      "contact_support_url": "https://link-to-contact-support.com/",
      "hide_contact_support_url": false,
	  "hide_logo_url" : false
  }
}
```

#### Endpoint URL

```csharp
CreateEmailCustomizationAsync(
    Models.CreateEmailCustomizationRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateEmailCustomizationRequest`](../../doc/models/create-email-customization-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CreateEmailCustomizationResponse](../../doc/models/create-email-customization-response.md).

## Example Usage

```csharp
CreateEmailCustomizationRequest body = new CreateEmailCustomizationRequest
{
    TemplateProperties = new TemplatePropertiesInputCreate
    {
    },
};

try
{
    ApiResponse<CreateEmailCustomizationResponse> result = await emailCustomizationController.CreateEmailCustomizationAsync(body);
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
| 403 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Delete Email Customization

**This endpoint is deprecated.**

<span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.10.0.cl or later</span>

Deletes the configuration for the email customization.

#### Pre-requisites

Requires `DEVELOPER` (**has developer privilege**) or `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `DEVELOPER` (**Has developer privilege**) privilege is required.

**NOTE**:This endpoint in currently in beta. Contact ThoughtSpot support to enable this on your instance.

#### Usage guidelines

- Call the search API endpoint to get the `template_identifier` from the response.
- Use that `template_identifier` as a parameter in this API request.

#### Endpoint URL

```csharp
DeleteEmailCustomizationAsync(
    string templateIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `templateIdentifier` | `string` | Template, Required | Unique ID or name of the email customization. |

## Response Type

`Task`

## Example Usage

```csharp
string templateIdentifier = "template_identifier6";
try
{
    await emailCustomizationController.DeleteEmailCustomizationAsync(templateIdentifier);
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
| 403 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Delete Org Email Customization

<span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.12.0.cl or later</span>

Deletes the configuration for the email customization.

#### Pre-requisites

Requires `DEVELOPER` (**has developer privilege**) or `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `DEVELOPER` (**Has developer privilege**) privilege is required.

**NOTE**:This endpoint in currently in beta. Contact ThoughtSpot support to enable this on your instance.

#### Usage guidelines

- Call the search API endpoint to get the `org_identifier` from the response.
- Use that `org_identifier` as a parameter in this API request.

#### Endpoint URL

```csharp
DeleteOrgEmailCustomizationAsync(
    Models.DeleteOrgEmailCustomizationRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`DeleteOrgEmailCustomizationRequest`](../../doc/models/delete-org-email-customization-request.md) | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
DeleteOrgEmailCustomizationRequest body = new DeleteOrgEmailCustomizationRequest
{
};

try
{
    await emailCustomizationController.DeleteOrgEmailCustomizationAsync(body);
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
| 403 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Search Email Customization

<span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.10.0.cl or later</span>

Search the email customization configuration if any set for the ThoughtSpot system.

#### Pre-requisites

Requires `DEVELOPER` (**has developer privilege**) or `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `DEVELOPER` (**Has developer privilege**) privilege is required.

**NOTE**:This endpoint in currently in beta. Contact ThoughtSpot support to enable this on your instance.

#### Endpoint URL

```csharp
SearchEmailCustomizationAsync(
    Models.SearchEmailCustomizationRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchEmailCustomizationRequest`](../../doc/models/search-email-customization-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [List<Models.CreateEmailCustomizationResponse>](../../doc/models/create-email-customization-response.md).

## Example Usage

```csharp
SearchEmailCustomizationRequest body = new SearchEmailCustomizationRequest
{
};

try
{
    ApiResponse<List<CreateEmailCustomizationResponse>> result = await emailCustomizationController.SearchEmailCustomizationAsync(body);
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
| 403 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Update Email Customization

<span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.12.0.cl or later</span>

Updates a customization configuration for the notification email.

#### Pre-requisites

Requires `DEVELOPER` (**has developer privilege**) or `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `DEVELOPER` (**Has developer privilege**) privilege is required.

**NOTE**:This endpoint in currently in beta. Contact ThoughtSpot support to enable this on your instance.

#### Usage guidelines

To update a custom configuration pass these parameters in your API request:

- A JSON map of configuration attributes `template_properties`. The following example shows a sample set of customization configuration:

```
{
  {
      "cta_button_bg_color": "#444DEA",
    	"cta_text_font_color": "#FFFFFF",
    	"primary_bg_color": "#D3DEF0",
        "logo_url": "https://storage.pardot.com/710713/1642089901EbkRibJq/TS_fullworkmark_darkmode.png",
  	    "font_family": "",
    	"product_name": "ThoughtSpot",
    	"footer_address": "444 Castro St, Suite 1000 Mountain View, CA 94041",
	    "footer_phone": "(800) 508-7008",
        "replacement_value_for_liveboard": "Dashboard",
    	"replacement_value_for_answer": "Chart",
    	"replacement_value_for_spot_iq": "AI Insights",
   	    "hide_footer_phone": false,
        "hide_footer_address": false,
        "hide_product_name": false,
    	"hide_manage_notification": false,
    	"hide_mobile_app_nudge": false,
    	"hide_privacy_policy": false,
     	"hide_ts_vocabulary_definitions": false,
    	"hide_error_message": false,
    	"hide_unsubscribe_link": false,
        "hide_notification_status": false,
    	"hide_modify_alert": false,
    	"company_website_url": "https://your-website.com/",
    	"company_privacy_policy_url" : "https://link-to-privacy-policy.com/",
        "contact_support_url": "https://link-to-contact-support.com/",
        "hide_contact_support_url": false,
	    "hide_logo_url" : false
  }
}
```

#### Endpoint URL

```csharp
UpdateEmailCustomizationAsync(
    Models.UpdateEmailCustomizationRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateEmailCustomizationRequest`](../../doc/models/update-email-customization-request.md) | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
UpdateEmailCustomizationRequest body = new UpdateEmailCustomizationRequest
{
    TemplateProperties = new TemplatePropertiesInputCreate
    {
    },
};

try
{
    await emailCustomizationController.UpdateEmailCustomizationAsync(body);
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
| 403 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Validate Email Customization

<span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.10.0.cl or later</span>

Validates the email customization configuration if any set for the ThoughtSpot system.

#### Pre-requisites

Requires `DEVELOPER` (**has developer privilege**) or `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the `DEVELOPER` (**Has developer privilege**) privilege is required.

**NOTE**:This endpoint in currently in beta. Contact ThoughtSpot support to enable this on your instance.

#### Endpoint URL

```csharp
ValidateEmailCustomizationAsync()
```

## Response Type

`Task`

## Example Usage

```csharp
try
{
    await emailCustomizationController.ValidateEmailCustomizationAsync();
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
| 403 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |

