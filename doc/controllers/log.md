# Log

```python
log_controller = client.log
```

## Class Name

`LogController`


# Fetch Logs

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Fetches security audit logs.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the [Admin Control](https://developers.thoughtspot.com/docs/rbac#_admin_control) privileges are required.

#### Usage guidelines

By default, the API retrieves logs for the last 24 hours. You can set a custom duration in EPOCH time. Make sure the log duration specified in your API request doesn’t exceed 24 hours. If you must fetch logs for a longer time range, modify the duration and make multiple sequential API requests.

Upon successful execution, the API returns logs with the following information:

* timestamp of the event
* event ID
* event type
* name and GUID of the user
* IP address of ThoughtSpot instance

For more information see [Audit logs Documentation](https://developers.thoughtspot.com/docs/audit-logs).

#### Endpoint URL

```python
def fetch_logs(self,
              body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`FetchLogsRequest`](../../doc/models/fetch-logs-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`List[LogResponse]`](../../doc/models/log-response.md).

## Example Usage

```python
body = FetchLogsRequest(
    get_all_logs=True
)

result = log_controller.fetch_logs(body)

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

