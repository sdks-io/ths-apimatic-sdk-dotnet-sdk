
# Delete Connection Configuration Request

*This model accepts additional fields of type object.*

## Structure

`DeleteConnectionConfigurationRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ConfigurationIdentifier` | `string` | Required | Unique ID or name of the configuration. |
| `ConnectionIdentifier` | `string` | Required | Unique ID or name of the connection. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "configuration_identifier": "configuration_identifier4",
  "connection_identifier": "connection_identifier4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

