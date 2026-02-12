
# Pdf Options Input

*This model accepts additional fields of type object.*

## Structure

`PdfOptionsInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IncludeCoverPage` | `bool?` | Optional | Indicates whether to include the cover page with the Liveboard title.<br><br>**Default**: `true` |
| `IncludeCustomLogo` | `bool?` | Optional | Indicates whether to include customized wide logo in the footer if available.<br><br>**Default**: `true` |
| `IncludeFilterPage` | `bool?` | Optional | Indicates whether to include a page with all applied filters.<br><br>**Default**: `true` |
| `IncludePageNumber` | `bool?` | Optional | Indicates whether to include page number in the footer of each page.<br><br>**Default**: `true` |
| `PageOrientation` | [`PageOrientation?`](../../doc/models/page-orientation.md) | Optional | Page orientation of the PDF.<br><br>**Default**: `PageOrientation.PORTRAIT` |
| `TruncateTable` | `bool?` | Optional | Indicates whether to include only the first page of the tables.<br><br>**Default**: `false` |
| `PageFooterText` | `string` | Optional | Text to include in the footer of each page. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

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

