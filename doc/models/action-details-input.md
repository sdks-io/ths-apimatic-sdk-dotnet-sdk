
# Action Details Input

Action details includes `Type` and configuration details of Custom Actions. Either Callback or URL is required.

*This model accepts additional fields of type object.*

## Structure

`ActionDetailsInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Callback` | [`CallbackInput`](../../doc/models/callback-input.md) | Optional | CALLBACK Custom Action Type |
| `Url` | [`UrlInput`](../../doc/models/url-input.md) | Optional | URL Custom Action Type |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "CALLBACK": {
    "reference": "reference8",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "URL": {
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
      }
    ],
    "url": "url8",
    "reference": "reference0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

