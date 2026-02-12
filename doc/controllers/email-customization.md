# Email Customization

```python
email_customization_controller = client.email_customization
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

```python
def create_email_customization(self,
                              body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateEmailCustomizationRequest`](../../doc/models/create-email-customization-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CreateEmailCustomizationResponse`](../../doc/models/create-email-customization-response.md).

## Example Usage

```python
body = CreateEmailCustomizationRequest(
    template_properties=TemplatePropertiesInputCreate()
)

result = email_customization_controller.create_email_customization(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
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

```python
def delete_email_customization(self,
                              template_identifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `template_identifier` | `str` | Template, Required | Unique ID or name of the email customization. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
template_identifier = 'template_identifier6'

result = email_customization_controller.delete_email_customization(template_identifier)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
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

```python
def delete_org_email_customization(self,
                                  body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`DeleteOrgEmailCustomizationRequest`](../../doc/models/delete-org-email-customization-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
body = DeleteOrgEmailCustomizationRequest()

result = email_customization_controller.delete_org_email_customization(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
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

```python
def search_email_customization(self,
                              body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchEmailCustomizationRequest`](../../doc/models/search-email-customization-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`List[CreateEmailCustomizationResponse]`](../../doc/models/create-email-customization-response.md).

## Example Usage

```python
body = SearchEmailCustomizationRequest()

result = email_customization_controller.search_email_customization(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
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

```python
def update_email_customization(self,
                              body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateEmailCustomizationRequest`](../../doc/models/update-email-customization-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
body = UpdateEmailCustomizationRequest(
    template_properties=TemplatePropertiesInputCreate()
)

result = email_customization_controller.update_email_customization(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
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

```python
def validate_email_customization(self)
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
result = email_customization_controller.validate_email_customization()

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |

