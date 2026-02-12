# Reports

```python
reports_controller = client.reports
```

## Class Name

`ReportsController`

## Methods

* [Export Answer Report](../../doc/controllers/reports.md#export-answer-report)
* [Export Liveboard Report](../../doc/controllers/reports.md#export-liveboard-report)


# Export Answer Report

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Exports an Answer in the given file format. You can download the Answer data as a PDF, PNG, CSV, or XLSX file.

Requires at least view access to the Answer.

#### Usage guidelines

In the request body, the GUID or name of the Answer and set `file_format`. The default file format is CSV.

**NOTE**:

* The downloadable file returned in API response file is extensionless. Please rename the downloaded file by typing in the relevant extension.
* HTML rendering is not supported for PDF exports of Answers with tables.

Optionally, you can define [runtime overrides](https://developers.thoughtspot.com/docs/fetch-data-and-report-apis#_runtime_overrides) to apply to the Answer data.

#### Endpoint URL

```python
def export_answer_report(self,
                        body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ExportAnswerReportRequest`](../../doc/models/export-answer-report-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type `binary`.

## Example Usage

```python
body = ExportAnswerReportRequest(
    file_format=FileFormat.CSV
)

result = reports_controller.export_answer_report(body)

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


# Export Liveboard Report

<span class="since-beta-tag">Version: 9.0.0.cl or later</span>

Exports a Liveboard and its visualizations in PDF, PNG, CSV, or XLSX file format.
The default `file_format` is CSV.

Requires at least view access to the Liveboard.

#### Usage guidelines

In the request body, specify the GUID or name of the Liveboard. To generate a Liveboard report with specific visualizations, add GUIDs or names of the visualizations.

**NOTE**:

* The downloadable file returned in API response file is extensionless. Please rename the downloaded file by typing in the relevant extension.

* Optionally, you can define [runtime overrides](https://developers.thoughtspot.com/docs/fetch-data-and-report-apis#_runtime_overrides) to apply to the Answer data.

* To include unsaved changes in the report, pass the `transient_pinboard_content` script generated from the `getExportRequestForCurrentPinboard` method in the Visual Embed SDK. Upon successful execution, the API returns the report with unsaved changes, including ad hoc changes to visualizations. For more information, see [Liveboard Report API](https://developers.thoughtspot.com/docs/fetch-data-and-report-apis#_liveboard_report_api).

* Starting with ThoughtSpot Cloud 10.9.0.cl release, the Liveboard can be exported in the PNG format in the resolution of your choice. To enable this on your instance, contact ThoughtSpot support. When this feature is enabled, the options `include_cover_page`,`include_filter_page` within the `png_options` will not be available for PNG exports.

* Starting with the ThoughtSpot Cloud 26.2.0.cl release,
  
  * Liveboards can be exported in CSV format.
    
    * All visualizations within a Liveboard can be exported as individual CSV files.
    * When exporting multiple visualizations or the entire Liveboard, the system returns the report as a compressed ZIP file containing the separate CSV files for each visualization.
  
  * Liveboards can also be exported in XLSX format.
    
    * All selected visualizations are consolidated into a single Excel workbook (.xlsx), with each visualization placed in its own worksheet (tab).
    * XLSX exports are limited to a maximum of 255 worksheets (tabs) per workbook.

#### Endpoint URL

```python
def export_liveboard_report(self,
                           body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ExportLiveboardReportRequest`](../../doc/models/export-liveboard-report-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `body` property of this instance returns the response data which is of type `binary`.

## Example Usage

```python
body = ExportLiveboardReportRequest(
    metadata_identifier='metadata_identifier2',
    file_format=FileFormat.PDF
)

result = reports_controller.export_liveboard_report(body)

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

