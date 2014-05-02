# JsonBind
The JsonBind object provide an object like a literal basic object but with internal binding system to a data source (FS, HTTP, other).

```javascript
var JsonBind = require("jsonivers").JsonBind;
```
This is a constructor to create an object bound on a source. The binding
is provided by a JsonAdapter what interface the object with the source.

The first parameter is the original data object. Use an empty object to create
an empty JsonBind or load the data from the source.

The second parameter is an instance of JsonAdapter.

## Methods

### _get( {function} callback ) -> {void}
This method load data from the datasource. The callback take an error object in argument.

### _save( {function} callback ) -> {void}
This method save data to the datasource. The callback take an error object in argument.

## Exemple

```javascript
var JsonBind = require("jsonivers").JsonBind;

var bind = new JsonBind({}, new JsonBind.FSAdapter({path: "./path/of/file"});
bind._get(function(err){
  if(err) throw err;
  
  for(var k in this){
    // processing...
  }
});
```

# JsonAdapter
An adapter is an object what provide the binding methods with the data source. An adapter may provide two methods:

- *get( {function} callback ) -> {void}*
- *save( {object} data, {function} callback ) -> {void}*