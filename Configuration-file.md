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


####Types:

widget types, for now it supports only a few widgets:


1. EditText
2. CheckBox
3. Spinner
4. (with your help, soon more will be added)