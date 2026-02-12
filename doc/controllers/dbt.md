# DBT

```python
dbt_controller = client.dbt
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

```python
def dbt_connection(self,
                  connection_name,
                  database_name,
                  import_type="DBT_CLOUD",
                  access_token=None,
                  dbt_url=None,
                  account_id=None,
                  project_id=None,
                  dbt_env_id=None,
                  project_name=None,
                  file_content=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `connection_name` | `str` | Form, Required | Name of the connection. |
| `database_name` | `str` | Form, Required | Name of the Database. |
| `import_type` | [`ImportType`](../../doc/models/import-type.md) | Form, Optional | Mention type of Import<br><br>**Default**: `"DBT_CLOUD"` |
| `access_token` | `str` | Form, Optional | Access token is mandatory when Import_Type is DBT_CLOUD. |
| `dbt_url` | `str` | Form, Optional | DBT URL is mandatory when Import_Type is DBT_CLOUD. |
| `account_id` | `str` | Form, Optional | Account ID is mandatory when Import_Type is DBT_CLOUD |
| `project_id` | `str` | Form, Optional | Project ID is mandatory when Import_Type is DBT_CLOUD |
| `dbt_env_id` | `str` | Form, Optional | DBT Environment ID" |
| `project_name` | `str` | Form, Optional | Name of the project |
| `file_content` | `typing.BinaryIO` | Form, Optional | Upload DBT Manifest and Catalog artifact files as a ZIP file. This field is Mandatory when Import Type is 'ZIP_FILE' |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type `Any`.

## Example Usage

```python
connection_name = 'connection_name6'

database_name = 'database_name8'

import_type = ImportType.DBT_CLOUD

result = dbt_controller.dbt_connection(
    connection_name,
    database_name,
    import_type=import_type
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


# Dbt Generate Sync Tml

<span class="since-beta-tag">Version: 9.9.0.cl or later</span>

Resynchronize the existing list of models, tables, worksheet tml’s and import them to Thoughtspot based on the DBT connection object.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) privilege or `DATAMANAGEMENT` (**Can manage data**) privilege, along with an existing DBT connection.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the following data control privileges may be required:

- `CAN_MANAGE_CUSTOM_CALENDAR`(**Can manage custom calendars**)
- `CAN_CREATE_OR_EDIT_CONNECTIONS` (**Can create/edit Connections**)
- `CAN_MANAGE_WORKSHEET_VIEWS_TABLES` (**Can manage data models**)

#### Endpoint URL

```python
def dbt_generate_sync_tml(self,
                         dbt_connection_identifier,
                         file_content=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `dbt_connection_identifier` | `str` | Form, Required | Unique ID of the DBT connection. |
| `file_content` | `typing.BinaryIO` | Form, Optional | Upload DBT Manifest and Catalog artifact files as a ZIP file. This field is mandatory if the connection was created with import_type ‘ZIP_FILE’ |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type `Any`.

## Example Usage

```python
dbt_connection_identifier = 'dbt_connection_identifier6'

result = dbt_controller.dbt_generate_sync_tml(dbt_connection_identifier)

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

```python
def dbt_generate_tml(self,
                    dbt_connection_identifier,
                    model_tables,
                    import_worksheets,
                    worksheets=None,
                    file_content=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `dbt_connection_identifier` | `str` | Form, Required | Unique ID of the DBT connection. |
| `model_tables` | `str` | Form, Required | List of Models and their respective Tables<br>Example: '[{"model_name": "model_name", "tables": ["table_name"]}]' |
| `import_worksheets` | [`ImportWorksheets`](../../doc/models/import-worksheets.md) | Form, Required | Mention the worksheet tmls to import |
| `worksheets` | `str` | Form, Optional | List of worksheets is mandatory when import_Worksheets is type SELECTED<br>Example: ["worksheet_name"] |
| `file_content` | `typing.BinaryIO` | Form, Optional | Upload DBT Manifest and Catalog artifact files as a ZIP file. This field is mandatory if the connection was created with import_type ‘ZIP_FILE’ |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type `Any`.

## Example Usage

```python
dbt_connection_identifier = 'dbt_connection_identifier6'

model_tables = 'model_tables8'

import_worksheets = ImportWorksheets.SELECTED

result = dbt_controller.dbt_generate_tml(
    dbt_connection_identifier,
    model_tables,
    import_worksheets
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

```python
def dbt_search(self)
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type [`List[DbtSearchResponse]`](../../doc/models/dbt-search-response.md).

## Example Usage

```python
result = dbt_controller.dbt_search()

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


# Delete Dbt Connection

<span class="since-beta-tag">Version: 9.9.0.cl or later</span>

Removes the specified DBT connection object from the ThoughtSpot system.

Requires `ADMINISTRATION` (**Can administer ThoughtSpot**) or `DATAMANAGEMENT` (**Can manage data ThoughtSpot**) privilege.
If [Role-Based Access Control (RBAC)](https://developers.thoughtspot.com/docs/rbac) is enabled on your instance, the following Data control privileges may be required:

- `CAN_MANAGE_CUSTOM_CALENDAR`(**Can manage custom calendars**)
- `CAN_CREATE_OR_EDIT_CONNECTIONS` (**Can create/edit Connections**)
- `CAN_MANAGE_WORKSHEET_VIEWS_TABLES` (**Can manage data models**)

#### Endpoint URL

```python
def delete_dbt_connection(self,
                         dbt_connection_identifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `dbt_connection_identifier` | `str` | Template, Required | Unique ID of the DBT Connection. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```python
dbt_connection_identifier = 'dbt_connection_identifier6'

result = dbt_controller.delete_dbt_connection(dbt_connection_identifier)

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

```python
def update_dbt_connection(self,
                         dbt_connection_identifier,
                         connection_name=None,
                         database_name=None,
                         import_type="DBT_CLOUD",
                         access_token=None,
                         dbt_url=None,
                         account_id=None,
                         project_id=None,
                         dbt_env_id=None,
                         project_name=None,
                         file_content=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `dbt_connection_identifier` | `str` | Form, Required | Unique ID of the DBT Connection. |
| `connection_name` | `str` | Form, Optional | Name of the connection. |
| `database_name` | `str` | Form, Optional | Name of the Database. |
| `import_type` | [`ImportType`](../../doc/models/import-type.md) | Form, Optional | Mention type of Import<br><br>**Default**: `"DBT_CLOUD"` |
| `access_token` | `str` | Form, Optional | Access token is mandatory when Import_Type is DBT_CLOUD. |
| `dbt_url` | `str` | Form, Optional | DBT URL is mandatory when Import_Type is DBT_CLOUD. |
| `account_id` | `str` | Form, Optional | Account ID is mandatory when Import_Type is DBT_CLOUD |
| `project_id` | `str` | Form, Optional | Project ID is mandatory when Import_Type is DBT_CLOUD |
| `dbt_env_id` | `str` | Form, Optional | DBT Environment ID" |
| `project_name` | `str` | Form, Optional | Name of the project |
| `file_content` | `typing.BinaryIO` | Form, Optional | Upload DBT Manifest and Catalog artifact files as a ZIP file. This field is Mandatory when Import Type is 'ZIP_FILE' |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type `Any`.

## Example Usage

```python
dbt_connection_identifier = 'dbt_connection_identifier6'

import_type = ImportType.DBT_CLOUD

result = dbt_controller.update_dbt_connection(
    dbt_connection_identifier,
    import_type=import_type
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

