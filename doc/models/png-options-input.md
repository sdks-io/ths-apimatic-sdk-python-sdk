
# Png Options Input

*This model accepts additional fields of type Any.*

## Structure

`PngOptionsInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `include_cover_page` | `bool` | Optional | Indicates whether to include the cover page with the Liveboard title.<br><br>**Default**: `False` |
| `include_filter_page` | `bool` | Optional | Indicates whether to include a page with all applied filters.<br><br>**Default**: `False` |
| `personalised_view_id` | `str` | Optional | Indicates personalised view of the Liveboard in case of png |
| `image_resolution` | `int` | Optional | Desired width of the Liveboard image in pixels. Ex. 1920 for Full HD image <br/> <span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.9.0.cl or later</span> |
| `image_scale` | `int` | Optional | The scale of the image in percentage. Ex. 100 for 100% scale. <br/> <span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.9.0.cl or later</span> |
| `include_header` | `bool` | Optional | Indicates whether to include the header of the liveboard. <br/> <span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.9.0.cl or later</span><br><br>**Default**: `False` |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "include_cover_page": false,
  "include_filter_page": false,
  "include_header": false,
  "personalised_view_id": "personalised_view_id2",
  "image_resolution": 238,
  "image_scale": 234,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

