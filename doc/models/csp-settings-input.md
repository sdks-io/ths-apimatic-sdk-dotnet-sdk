
# Csp Settings Input

Input for CSP (Content Security Policy) settings.

*This model accepts additional fields of type object.*

## Structure

`CspSettingsInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ConnectSrcUrls` | `List<string>` | Optional | Allowed URLs for connect-src directive. |
| `FontSrcUrls` | `List<string>` | Optional | Allowed URLs for font-src directive. |
| `VisualEmbedHosts` | `List<string>` | Optional | Allowed hosts for visual embed (frame-ancestors directive). |
| `IframeSrcUrls` | `List<string>` | Optional | Allowed URLs for frame-src directive. |
| `ImgSrcUrls` | `List<string>` | Optional | Allowed URLs for img-src directive. |
| `ScriptSrcUrls` | [`ScriptSrcUrlsInput`](../../doc/models/script-src-urls-input.md) | Optional | Input for script-src CSP settings. |
| `StyleSrcUrls` | `List<string>` | Optional | Allowed URLs for style-src directive. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "connect_src_urls": [
    "connect_src_urls7",
    "connect_src_urls8"
  ],
  "font_src_urls": [
    "font_src_urls6",
    "font_src_urls7",
    "font_src_urls8"
  ],
  "visual_embed_hosts": [
    "visual_embed_hosts1",
    "visual_embed_hosts2",
    "visual_embed_hosts3"
  ],
  "iframe_src_urls": [
    "iframe_src_urls6"
  ],
  "img_src_urls": [
    "img_src_urls7",
    "img_src_urls6"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

