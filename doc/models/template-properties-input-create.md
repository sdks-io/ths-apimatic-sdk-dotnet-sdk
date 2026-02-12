
# Template Properties Input Create

Email customization configuration properties

*This model accepts additional fields of type object.*

## Structure

`TemplatePropertiesInputCreate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CtaButtonBgColor` | `string` | Optional | Background color for call-to-action button in hex format |
| `CtaTextFontColor` | `string` | Optional | Text color for call-to-action button in hex format |
| `PrimaryBgColor` | `string` | Optional | Primary background color in hex format |
| `HomeUrl` | `string` | Optional | Home page URL (HTTP/HTTPS only) |
| `LogoUrl` | `string` | Optional | Logo image URL (HTTP/HTTPS only) |
| `FontFamily` | `string` | Optional | Font family for email content (e.g., Arial, sans-serif) |
| `ProductName` | `string` | Optional | Product name to display |
| `FooterAddress` | `string` | Optional | Footer address text |
| `FooterPhone` | `string` | Optional | Footer phone number |
| `ReplacementValueForLiveboard` | `string` | Optional | Replacement value for Liveboard |
| `ReplacementValueForAnswer` | `string` | Optional | Replacement value for Answer |
| `ReplacementValueForSpotIq` | `string` | Optional | Replacement value for SpotIQ |
| `HideFooterAddress` | `bool?` | Optional | Whether to hide footer address |
| `HideFooterPhone` | `bool?` | Optional | Whether to hide footer phone number |
| `HideManageNotification` | `bool?` | Optional | Whether to hide manage notification link |
| `HideMobileAppNudge` | `bool?` | Optional | Whether to hide mobile app nudge |
| `HidePrivacyPolicy` | `bool?` | Optional | Whether to hide privacy policy link |
| `HideProductName` | `bool?` | Optional | Whether to hide product name |
| `HideTsVocabularyDefinitions` | `bool?` | Optional | Whether to hide ThoughtSpot vocabulary definitions |
| `HideNotificationStatus` | `bool?` | Optional | Whether to hide notification status |
| `HideErrorMessage` | `bool?` | Optional | Whether to hide error message |
| `HideUnsubscribeLink` | `bool?` | Optional | Whether to hide unsubscribe link |
| `HideModifyAlert` | `bool?` | Optional | Whether to hide modify alert |
| `CompanyPrivacyPolicyUrl` | `string` | Optional | Company privacy policy URL (HTTP/HTTPS only) |
| `CompanyWebsiteUrl` | `string` | Optional | Company website URL (HTTP/HTTPS only) |
| `ContactSupportUrl` | `string` | Optional | Contact support url (HTTP/HTTPS only). <br/>  <span class="since-beta-tag">Version: 26.2.0.cl or later</span> |
| `HideContactSupportUrl` | `bool?` | Optional | Whether to hide contact support url. <br/>  <span class="since-beta-tag">Version: 26.2.0.cl or later</span> |
| `HideLogoUrl` | `bool?` | Optional | Whether to hide logo <br/>  <span class="since-beta-tag">Version: 26.4.0.cl or later</span> |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "cta_button_bg_color": "cta_button_bg_color0",
  "cta_text_font_color": "cta_text_font_color0",
  "primary_bg_color": "primary_bg_color8",
  "home_url": "home_url4",
  "logo_url": "logo_url4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

