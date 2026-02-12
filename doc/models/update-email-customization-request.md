
# Update Email Customization Request

*This model accepts additional fields of type object.*

## Structure

`UpdateEmailCustomizationRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TemplateProperties` | [`TemplatePropertiesInputCreate`](../../doc/models/template-properties-input-create.md) | Required | Email customization configuration as key value pair |
| `OrgIdentifier` | `string` | Optional | Unique ID or name of org |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "template_properties": {
    "cta_button_bg_color": "cta_button_bg_color8",
    "cta_text_font_color": "cta_text_font_color8",
    "primary_bg_color": "primary_bg_color0",
    "home_url": "home_url2",
    "logo_url": "logo_url6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "org_identifier": "org_identifier8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

