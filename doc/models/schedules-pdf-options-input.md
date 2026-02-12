
# Schedules Pdf Options Input

Options for PDF export.

*This model accepts additional fields of type object.*

## Structure

`SchedulesPdfOptionsInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CompleteLiveboard` | `bool?` | Optional | Indicates whether to include complete Liveboard. |
| `IncludeCoverPage` | `bool?` | Optional | Indicates whether to include cover page with the Liveboard title. |
| `IncludeCustomLogo` | `bool?` | Optional | Indicates whether to include customized wide logo in the footer if available. |
| `IncludeFilterPage` | `bool?` | Optional | Indicates whether to include a page with all applied filters. |
| `IncludePageNumber` | `bool?` | Optional | Indicates whether to include page number in the footer of each page |
| `PageFooterText` | `string` | Optional | Text to include in the footer of each page. |
| `PageOrientation` | `string` | Optional | Page orientation of the PDF. |
| `PageSize` | [`PageSize?`](../../doc/models/page-size.md) | Optional | Page size. |
| `TruncateTable` | `bool?` | Optional | Indicates whether to include only first page of the tables. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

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

