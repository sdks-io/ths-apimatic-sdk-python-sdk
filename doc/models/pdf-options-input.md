
# Pdf Options Input

*This model accepts additional fields of type Any.*

## Structure

`PdfOptionsInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `include_cover_page` | `bool` | Optional | Indicates whether to include the cover page with the Liveboard title.<br><br>**Default**: `True` |
| `include_custom_logo` | `bool` | Optional | Indicates whether to include customized wide logo in the footer if available.<br><br>**Default**: `True` |
| `include_filter_page` | `bool` | Optional | Indicates whether to include a page with all applied filters.<br><br>**Default**: `True` |
| `include_page_number` | `bool` | Optional | Indicates whether to include page number in the footer of each page.<br><br>**Default**: `True` |
| `page_orientation` | [`PageOrientation`](../../doc/models/page-orientation.md) | Optional | Page orientation of the PDF.<br><br>**Default**: `"PORTRAIT"` |
| `truncate_table` | `bool` | Optional | Indicates whether to include only the first page of the tables.<br><br>**Default**: `False` |
| `page_footer_text` | `str` | Optional | Text to include in the footer of each page. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "include_cover_page": true,
  "include_custom_logo": true,
  "include_filter_page": true,
  "include_page_number": true,
  "page_orientation": "PORTRAIT",
  "truncate_table": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

