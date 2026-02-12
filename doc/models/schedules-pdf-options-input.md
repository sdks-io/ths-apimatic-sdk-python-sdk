
# Schedules Pdf Options Input

Options for PDF export.

*This model accepts additional fields of type Any.*

## Structure

`SchedulesPdfOptionsInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `complete_liveboard` | `bool` | Optional | Indicates whether to include complete Liveboard. |
| `include_cover_page` | `bool` | Optional | Indicates whether to include cover page with the Liveboard title. |
| `include_custom_logo` | `bool` | Optional | Indicates whether to include customized wide logo in the footer if available. |
| `include_filter_page` | `bool` | Optional | Indicates whether to include a page with all applied filters. |
| `include_page_number` | `bool` | Optional | Indicates whether to include page number in the footer of each page |
| `page_footer_text` | `str` | Optional | Text to include in the footer of each page. |
| `page_orientation` | `str` | Optional | Page orientation of the PDF. |
| `page_size` | [`PageSize`](../../doc/models/page-size.md) | Optional | Page size. |
| `truncate_table` | `bool` | Optional | Indicates whether to include only first page of the tables. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "complete_liveboard": false,
  "include_cover_page": false,
  "include_custom_logo": false,
  "include_filter_page": false,
  "include_page_number": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

