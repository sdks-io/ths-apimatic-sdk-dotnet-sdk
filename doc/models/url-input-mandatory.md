
# Url Input Mandatory

URL Custom Action Type

*This model accepts additional fields of type object.*

## Structure

`UrlInputMandatory`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Authentication` | [`AuthenticationInput`](../../doc/models/authentication-input.md) | Optional | Authorization type for the custom action. |
| `Parameters` | [`List<ParametersListItemInput>`](../../doc/models/parameters-list-item-input.md) | Optional | Query parameters for url. |
| `Url` | `string` | Required | Request Url for the Custom action. |
| `Reference` | `string` | Optional | Reference name. By default the value will be set to action name |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "authentication": {
    "API_Key": {
      "key": "key8",
      "value": "value0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "Basic_Auth": {
      "password": "password2",
      "username": "username2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "Bearer_Token": "Bearer_Token6",
    "No_Auth": "No_Auth8",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "parameters": [
    {
      "key": "key4",
      "value": "value6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "key": "key4",
      "value": "value6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "key": "key4",
      "value": "value6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "url": "url2",
  "reference": "reference6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

