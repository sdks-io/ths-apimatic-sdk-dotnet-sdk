
# Response Custom Action

Custom action details

*This model accepts additional fields of type object.*

## Structure

`ResponseCustomAction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ActionDetails` | [`ActionDetails`](../../doc/models/action-details.md) | Required | Type and Configuration for Custom Actions |
| `DefaultActionConfig` | [`DefaultActionConfig`](../../doc/models/default-action-config.md) | Required | Default Custom action configuration. This includes the custom action's visibility across all visualizations and Answers. By default, a custom action is added to all visualizations and Answers. |
| `Id` | `string` | Required | Unique Id of the custom action. |
| `MetadataAssociation` | [`List<MetadataAssociationItem>`](../../doc/models/metadata-association-item.md) | Optional | Metadata objects to assign the the custom action to. |
| `Name` | `string` | Required | Unique name of the custom action. |
| `UserGroups` | [`List<ObjectIdAndName>`](../../doc/models/object-id-and-name.md) | Optional | Unique ID or name of the User groups which are associated with the custom action. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "action_details": {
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
  },
  "default_action_config": {
    "visibility": false,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "id": "id2",
  "metadata_association": [
    {
      "action_config": {
        "position": "position8",
        "visibility": false,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "identifier": "identifier0",
      "type": "type8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "action_config": {
        "position": "position8",
        "visibility": false,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "identifier": "identifier0",
      "type": "type8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "name": "name2",
  "user_groups": [
    {
      "id": "id6",
      "name": "name6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "id6",
      "name": "name6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

