# Jobs

```python
jobs_controller = client.jobs
```

## Class Name

`JobsController`


# Search Channel History

<span class="since-beta-tag">Version: 26.4.0.cl or later</span>

Searches delivery history for communication channels such as webhooks. Returns channel-level delivery status for each job execution record. Use this to monitor channel health and delivery success rates across events.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) or `DEVELOPER` (**Has developer privilege**) privilege. If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, users with `CAN_MANAGE_WEBHOOKS` (**Can manage webhooks**) privilege are also authorized to perform this action.

**NOTE**: When `channel_type` is `WEBHOOK`, the following constraints apply:

- `job_ids`, `channel_identifiers`, and `events` each accept at most one element.
- When `job_ids` is provided, it is used as the sole lookup key and other filter fields are ignored.
- When `job_ids` is not provided, `channel_identifiers` and `events` are both required. Each must contain exactly one element, and the event object must include the `identifier` field.
- Records older than the configured retention period are not returned.

#### Endpoint URL

```python
def search_channel_history(self,
                          body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchChannelHistoryRequest`](../../doc/models/search-channel-history-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`SearchChannelHistoryResponse`](../../doc/models/search-channel-history-response.md).

## Example Usage

```python
body = SearchChannelHistoryRequest()

result = jobs_controller.search_channel_history(body)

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

