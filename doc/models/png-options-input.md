
# Png Options Input

*This model accepts additional fields of type object.*

## Structure

`PngOptionsInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IncludeCoverPage` | `bool?` | Optional | Indicates whether to include the cover page with the Liveboard title.<br><br>**Default**: `false` |
| `IncludeFilterPage` | `bool?` | Optional | Indicates whether to include a page with all applied filters.<br><br>**Default**: `false` |
| `PersonalisedViewId` | `string` | Optional | Indicates personalised view of the Liveboard in case of png |
| `ImageResolution` | `int?` | Optional | Desired width of the Liveboard image in pixels. Ex. 1920 for Full HD image <br/> <span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.9.0.cl or later</span> |
| `ImageScale` | `int?` | Optional | The scale of the image in percentage. Ex. 100 for 100% scale. <br/> <span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.9.0.cl or later</span> |
| `IncludeHeader` | `bool?` | Optional | Indicates whether to include the header of the liveboard. <br/> <span class="since-beta-tag">Beta</span> <span class="since-beta-tag">Version: 10.9.0.cl or later</span><br><br>**Default**: `false` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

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

