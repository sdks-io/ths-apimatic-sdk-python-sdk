# Custom Calendars

```python
custom_calendars_controller = client.custom_calendars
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

```python
def create_calendar(self,
                   body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateCalendarRequest`](../../doc/models/create-calendar-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`CalendarResponse`](../../doc/models/calendar-response.md).

## Example Usage

```python
body = CreateCalendarRequest(
    name='name6',
    creation_method=CreationMethod.FROM_INPUT_PARAMS,
    table_reference=ExternalTableInput(
        connection_identifier='connection_identifier4',
        table_name='table_name6'
    ),
    calendar_type=CalendarType.MONTH_OFFSET,
    month_offset=MonthOffset.JANUARY,
    start_day_of_week=StartDayOfWeek.SUNDAY
)

result = custom_calendars_controller.create_calendar(body)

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


# Delete Calendar

<span class="since-beta-tag">Version: 10.12.0.cl or later</span>

Deletes a [custom calendar](https://docs.thoughtspot.com/cloud/latest/connections-cust-cal).

Requires `DATAMANAGEMENT` (**Can manage data**) or `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your ThoughtSpot instance, the `CAN_MANAGE_CUSTOM_CALENDAR` (**Can manage custom calendars**) privilege is required.

#### Usage guidelines

To delete a custom calendar, specify the calendar ID as a path parameter in the request URL.

#### Endpoint URL

```python
def delete_calendar(self,
                   calendar_identifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `calendar_identifier` | `str` | Template, Required | Unique ID or name of the Calendar. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
calendar_identifier = 'calendar_identifier2'

result = custom_calendars_controller.delete_calendar(calendar_identifier)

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

```python
def generate_csv(self,
                body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`GenerateCsvRequest`](../../doc/models/generate-csv-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type `Any`.

## Example Usage

```python
body = GenerateCsvRequest(
    start_date='start_date0',
    end_date='end_date6',
    calendar_type=CalendarType.MONTH_OFFSET,
    month_offset=MonthOffset1.JANUARY,
    start_day_of_week=StartDayOfWeek.SUNDAY
)

result = custom_calendars_controller.generate_csv(body)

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


# Search Calendars

<span class="since-beta-tag">Version: 10.12.0.cl or later</span>

Gets a list of [custom calendars](https://docs.thoughtspot.com/cloud/latest/connections-cust-cal).

Requires `DATAMANAGEMENT` (**Can manage data**) or `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your ThoughtSpot instance, the `CAN_MANAGE_CUSTOM_CALENDAR` (**Can manage custom calendars**) privilege is required.

#### Usage guidelines

By default, the API returns a list of custom calendars for all connection objects. To retrieve custom calendar details for a particular connection, specify the connection ID. You can also use other search parameters such as `name_pattern` and `sort_options` as search filters.

The `name_pattern` parameter filters and returns only those objects that match the specified pattern. Use `%` as a wildcard for pattern matching.

#### Endpoint URL

```python
def search_calendars(self,
                    body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchCalendarsRequest`](../../doc/models/search-calendars-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`List[CalendarResponse]`](../../doc/models/calendar-response.md).

## Example Usage

```python
body = SearchCalendarsRequest(
    record_offset=0,
    record_size=10
)

result = custom_calendars_controller.search_calendars(body)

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

```python
def update_calendar(self,
                   calendar_identifier,
                   body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `calendar_identifier` | `str` | Template, Required | Unique Id or name of the calendar. |
| `body` | [`UpdateCalendarRequest`](../../doc/models/update-calendar-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
calendar_identifier = 'calendar_identifier2'

body = UpdateCalendarRequest(
    table_reference=ExternalTableInput(
        connection_identifier='connection_identifier4',
        table_name='table_name6'
    ),
    update_method=UpdateMethod.FROM_INPUT_PARAMS,
    calendar_type=CalendarType.MONTH_OFFSET,
    month_offset=MonthOffset.JANUARY,
    start_day_of_week=StartDayOfWeek2.SUNDAY
)

result = custom_calendars_controller.update_calendar(
    calendar_identifier,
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

