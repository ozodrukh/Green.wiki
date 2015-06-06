To create a configuration file, simply create a json file in raw folder, or load it from anywhere.


```json
  "API Module":[
    {
      "key": "productFlavor",
      "type": "Spinner",
      "value": 1,
      "entities": {
        "#0": "ProductionMode",
        "#1": "DeveloperMode"
      }
    },
    {
      "key": "endpoint",
      "type": "EditText",
      "hint": "Endpoint url"
    }
  ]
```

This little json creates a card with `API Module` title on the top of card, and 2 views inside.
First one is Spinner with key `productFlavor`, key is need for further value tracking in listener, 1st item selected (`value` attribute reference for default selection), and entities. 

Notice  keys in entities are ignored.

Second is EditText, with `endpoint` key and hint inside. You can also provide default value with `value` attribute


###Types:
Here is limited widgets available in `type` option.
#####EditText
creates editable text view, available next options for customizing:<br />
`key` - (String) configuration name to get value from `ConfigurationView#getConfiguration()` <br />
`value` - (String) default text value for EditText, e.g `EditText#setText`<br />
`hint` - (String) a hint for EditText, `EditText#setHint`<br />
#####Spinner
A view that displays one child at a time and lets the user pick among them.
The items in the Spinner come from the `entities` value associated with this view.<br />
`key` - (String) configuration name to get value from `ConfigurationView#getConfiguration()` <br />
`value` - (int) default selected item, e.g `Spinner#setSelection(int)`<br />
`entities` - (JSON object) with sequence of `key=value(string)` to create an Adapter for this view, note `key` of item is ignored<br />
#####CheckBox
A checkbox is a specific type of two-states button that can be either
checked or unchecked. A example usage of a checkbox inside your activity
would be the following: <br />
`key` - (String) configuration name to get value from `ConfigurationView#getConfiguration()` <br />
`value` - (boolean) checking state of view, e.g `CheckBox.setChecked(boolean)`<br />,
`title` - (String) title on the left side of CheckBox