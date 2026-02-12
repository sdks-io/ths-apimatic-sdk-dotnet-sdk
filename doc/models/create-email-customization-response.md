
# Create Email Customization Response

*This model accepts additional fields of type object.*

## Structure

`CreateEmailCustomizationResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TenantId` | `string` | Required | Tenant ID |
| `Org` | [`OrgType`](../../doc/models/org-type.md) | Required | - |
| `Name` | `string` | Required | Email customization name. |
| `TemplateProperties` | `object` | Required | Customization configuration for the email |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "tenant_id": "tenant_id8",
  "org": {
    "name": "name6",
    "id": 36,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "name": "name8",
  "template_properties": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

