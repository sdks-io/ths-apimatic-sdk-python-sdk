# Webhooks

```python
webhooks_controller = client.webhooks
```

## Class Name

`WebhooksController`

## Methods

* [Create Webhook Configuration](../../doc/controllers/webhooks.md#create-webhook-configuration)
* [Delete Webhook Configurations](../../doc/controllers/webhooks.md#delete-webhook-configurations)
* [Get Webhook Storage Config](../../doc/controllers/webhooks.md#get-webhook-storage-config)
* [Search Webhook Configurations](../../doc/controllers/webhooks.md#search-webhook-configurations)
* [Update Webhook Configuration](../../doc/controllers/webhooks.md#update-webhook-configuration)


# Create Webhook Configuration

<span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.14.0.cl or later</span>

Creates a new webhook configuration to receive notifications for specified events. The webhook will be triggered when the configured events occur in the system.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) or `DEVELOPER` (**Has developer privilege**) privilege. If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, users with `CAN_MANAGE_WEBHOOKS` (**Can manage webhooks**) privilege are also authorized to perform this action.

#### Endpoint URL

```python
def create_webhook_configuration(self,
                                body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateWebhookConfigurationRequest`](../../doc/models/create-webhook-configuration-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`WebhookResponse`](../../doc/models/webhook-response.md).

## Example Usage

```python
body = CreateWebhookConfigurationRequest(
    name='name6',
    url='url0',
    events=[
        Event.LIVEBOARD_SCHEDULE,
        Event.LIVEBOARD_SCHEDULE,
        Event.LIVEBOARD_SCHEDULE
    ]
)

result = webhooks_controller.create_webhook_configuration(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Example Response *(as JSON)*

```json
{
  "id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "name": "My Liveboard Webhook",
  "description": "Webhook to notify external system about liveboard schedules",
  "org": {
    "id": "0",
    "name": "Primary"
  },
  "url": "https://myapp.example.com/webhooks/thoughtspot",
  "url_params": {
    "api_key": "abc123",
    "version": "v1"
  },
  "events": [
    "LIVEBOARD_SCHEDULE"
  ],
  "authentication": {
    "BEARER_TOKEN": "***"
  },
  "signature_verification": {
    "type": "HMAC_SHA256",
    "header": "X-Webhook-Signature",
    "algorithm": "SHA256",
    "secret": "***"
  },
  "creation_time_in_millis": 1724277430243,
  "modification_time_in_millis": 1724277430243,
  "additional_headers": [
    {
      "key": "Custom-Header",
      "value": "value1"
    },
    {
      "key": "Custom-Header-2",
      "value": "value2"
    }
  ],
  "created_by": {
    "id": "8e3f2a7b-9c4d-4e5f-8a1b-7c9d3e6f4a2b",
    "name": "sarah_chen"
  },
  "last_modified_by": {
    "id": "8e3f2a7b-9c4d-4e5f-8a1b-7c9d3e6f4a2b",
    "name": "sarah_chen"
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


# Delete Webhook Configurations

<span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.14.0.cl or later</span>

Deletes one or more webhook configurations by their unique id or name. Returns status of each deletion operation, including successfully deleted webhooks and any failures with error details.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) or `DEVELOPER` (**Has developer privilege**) privilege. If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, users with `CAN_MANAGE_WEBHOOKS` (**Can manage webhooks**) privilege are also authorized to perform this action.

#### Endpoint URL

```python
def delete_webhook_configurations(self,
                                 body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`DeleteWebhookConfigurationsRequest`](../../doc/models/delete-webhook-configurations-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`WebhookDeleteResponse`](../../doc/models/webhook-delete-response.md).

## Example Usage

```python
body = DeleteWebhookConfigurationsRequest(
    webhook_identifiers=[
        'webhook_identifiers9',
        'webhook_identifiers8',
        'webhook_identifiers7'
    ]
)

result = webhooks_controller.delete_webhook_configurations(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Example Response *(as JSON)*

```json
{
  "deleted_count": 2,
  "failed_count": 0,
  "deleted_webhooks": [
    {
      "id": "b9e3d8f2-4c7a-4e1b-8d3c-5f9a2b7e4c6d",
      "name": "Old Webhook 1",
      "description": "First webhook to be deleted",
      "org": {
        "id": "0",
        "name": "Primary"
      },
      "url": "https://old-service.example.com/webhook1",
      "events": [
        "LIVEBOARD_SCHEDULE"
      ],
      "authentication": {
        "BEARER_TOKEN": "***"
      },
      "creation_time_in_millis": 1724274600000,
      "modification_time_in_millis": 1724274600000,
      "created_by": {
        "id": "1f4e7b2d-9c3a-4e6f-8b1d-3e7c5a9b2f4e",
        "name": "jennifer_patel"
      }
    },
    {
      "id": "e7c4a1f8-2b5d-4a9e-7c3f-8b1e5d4a7c9b",
      "name": "Old Webhook 2",
      "description": "Second webhook to be deleted",
      "org": {
        "id": "0",
        "name": "Primary"
      },
      "url": "https://old-service.example.com/webhook2",
      "events": [
        "LIVEBOARD_SCHEDULE"
      ],
      "authentication": {
        "API_KEY": {
          "key": "X-API-Key",
          "value": "***"
        }
      },
      "creation_time_in_millis": 1724275530123,
      "modification_time_in_millis": 1724275530123,
      "created_by": {
        "id": "9a5c2e8f-4b7d-4c1e-9f2a-6c8e3b5d7a4c",
        "name": "david_thompson"
      }
    }
  ],
  "failed_webhooks": []
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Get Webhook Storage Config

<span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 26.4.0.cl or later</span>

Get storage config information for a webhook configuration. This endpoint provides ThoughtSpot's identity information and IAM policy configuration required for customers to set up cross-account access to their S3 buckets.

The setup info returned depends on the ThoughtSpot cluster type:

- For AWS clusters: Returns `aws_config` with STS AssumeRole configuration
- For GCP clusters: Returns `gcp_config` with STS AssumeRoleWithWebIdentity configuration

**Note:** This endpoint only returns data if the webhook has a storage destination configured.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) or `DEVELOPER` (**Has developer privilege**) privilege. If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, users with `CAN_MANAGE_WEBHOOKS` (**Can manage webhooks**) privilege are also authorized to perform this action.

#### Endpoint URL

```python
def get_webhook_storage_config(self,
                              webhook_identifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `webhook_identifier` | `str` | Template, Required | Unique ID or name of the webhook configuration. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`StorageSetupInfo`](../../doc/models/storage-setup-info.md).

## Example Usage

```python
webhook_identifier = 'webhook_identifier0'

result = webhooks_controller.get_webhook_storage_config(webhook_identifier)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Example Response *(as JSON)*

```json
{
  "cluster_type": "AWS",
  "storage_type": "AWS_S3",
  "aws_config": {
    "thoughtspot_aws_account_id": "123456789012",
    "trust_policy_template": {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Effect": "Allow",
          "Principal": {
            "AWS": "arn:aws:iam::123456789012:root"
          },
          "Action": "sts:AssumeRole",
          "Condition": {
            "StringEquals": {
              "sts:ExternalId": "ts-webhook-a1b2c3d4-7890"
            }
          }
        }
      ]
    },
    "setup_instructions": [
      "1. Create an IAM role in your AWS account",
      "2. Copy the trust policy template and attach it to your role",
      "3. Attach S3 permissions (s3:PutObject, s3:PutObjectAcl) to the role",
      "4. Use the role ARN in your webhook storage configuration"
    ]
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. Webhook not found or does not have storage destination configured. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 401 | Unauthorized access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Search Webhook Configurations

<span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.14.0.cl or later</span>

Searches for webhook configurations based on various criteria such as Org, webhook identifier, event type, with support for pagination and sorting. Returns matching webhook configurations with their complete details.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) or `DEVELOPER` (**Has developer privilege**) privilege. If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, users with `CAN_MANAGE_WEBHOOKS` (**Can manage webhooks**) privilege are also authorized to perform this action.

#### Endpoint URL

```python
def search_webhook_configurations(self,
                                 body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchWebhookConfigurationsRequest`](../../doc/models/search-webhook-configurations-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`WebhookSearchResponse`](../../doc/models/webhook-search-response.md).

## Example Usage

```python
body = SearchWebhookConfigurationsRequest(
    record_offset=0,
    record_size=50
)

result = webhooks_controller.search_webhook_configurations(body)

if result.is_success():
    print(result.body)
elif result.is_error():
    print(result.errors)
```

## Example Response *(as JSON)*

```json
{
  "webhooks": [
    {
      "id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "name": "Liveboard Schedule Webhook",
      "description": "Webhook for liveboard schedule notifications",
      "org": {
        "id": "0",
        "name": "Primary"
      },
      "url": "https://myapp.example.com/webhooks",
      "url_params": {
        "api_key": "abc123"
      },
      "events": [
        "LIVEBOARD_SCHEDULE"
      ],
      "authentication": {
        "BEARER_TOKEN": "***"
      },
      "signature_verification": {
        "type": "HMAC_SHA256",
        "header": "X-Webhook-Signature",
        "algorithm": "SHA256",
        "secret": "***"
      },
      "creation_time_in_millis": 1724277430243,
      "modification_time_in_millis": 1724278215123,
      "additional_headers": [
        {
          "key": "Custom-Header",
          "value": "value1"
        },
        {
          "key": "Custom-Header-2",
          "value": "value2"
        }
      ],
      "created_by": {
        "id": "8e3f2a7b-9c4d-4e5f-8a1b-7c9d3e6f4a2b",
        "name": "sarah_chen"
      },
      "last_modified_by": {
        "id": "2c9a7e4f-6b3d-4a8e-9f1c-5e7a3b9c2d6f",
        "name": "alex_kim"
      }
    },
    {
      "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "name": "API Key Webhook",
      "description": "Webhook with API key authentication",
      "org": {
        "id": "0",
        "name": "Primary"
      },
      "url": "https://api.example.com/notifications",
      "events": [
        "LIVEBOARD_SCHEDULE"
      ],
      "authentication": {
        "API_KEY": {
          "key": "X-API-Key",
          "value": "***"
        }
      },
      "creation_time_in_millis": 1724275845987,
      "modification_time_in_millis": 1724275845987,
      "created_by": {
        "id": "7d5e9f2a-4b8c-4d6e-9a3b-5c7e1f4a8b2d",
        "name": "mike_rodriguez"
      }
    }
  ],
  "pagination": {
    "record_offset": 0,
    "record_size": 50,
    "total_count": 2,
    "has_more": false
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


# Update Webhook Configuration

<span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.14.0.cl or later</span>

Updates an existing webhook configuration by its unique id or name. Only the provided fields will be updated.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) or `DEVELOPER` (**Has developer privilege**) privilege. If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, users with `CAN_MANAGE_WEBHOOKS` (**Can manage webhooks**) privilege are also authorized to perform this action.

#### Endpoint URL

```python
def update_webhook_configuration(self,
                                webhook_identifier,
                                body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `webhook_identifier` | `str` | Template, Required | Unique ID or name of the webhook configuration. |
| `body` | [`UpdateWebhookConfigurationRequest`](../../doc/models/update-webhook-configuration-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
webhook_identifier = 'webhook_identifier0'

body = UpdateWebhookConfigurationRequest()

result = webhooks_controller.update_webhook_configuration(
    webhook_identifier,
    body
)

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
| 403 | Forbidden access. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Unexpected error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |

