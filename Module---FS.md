```javascript
var jsoniverFS = require("jsonivers").fs;
```

This module provide utilities to read and write JSON data on filesystem.

### readJsonFile( *{string}* filePath, *{function}* callback ) → *{void}*
This method read a JSON file on the filesystem asynchronously.
The callback take two parameters : the **error** object and an object representing the read **data**.

```javascript
var jsonivers = require('jsonivers');
jsonivers.fs.readJsonFile('./path/to/file.json', function(err, data){
	if(err) throw err;
	process(data);
});
```

### readJsonFileSync( *{string}* filePath ) → *{object}*
This method read a JSON file on the filesystem synchronously.
It return an object representing the read data. Can throw error if fail.

```javascript
var jsonivers = require('jsonivers');
var data = jsonivers.fs.readJsonFileSync('./path/to/file.json');
process(data);
```

### writeJsonFile( *{string}* filePath, *{object}* data, *{function}* callback ) → *{void}*
This method serialize an object to JSON  and write it on filesystem asynchronously.
The callback take an error object in parameter.

```javascript
var jsonivers = require('jsonivers');
var data = {foo:"bar", some:"other"};
jsonivers.fs.writeJsonFile('./path/to/file.json', data, function(err){
	if(err) throw err;
});
```

### writeJsonFileSync( *{string}* filePath, *{object}* data ) → *{void}*
This method serialize an object to JSON  and write it on filesystem synchronously.
Can throw error if fail.

```javascript
var jsonivers = require('jsonivers');
var data = {foo:"bar", some:"other"};
jsonivers.fs.writeJsonFileSync('./path/to/file.json', data);
```

### writeHumanJsonFile(*{string}* filePath, *{object}* data, *{function}* callback) → *{void}*
This method serialize an object to human readable JSON and write it on filesystem asynchronously.
That take longer than non human readable method. 
The callback take an error object in parameter.

```javascript
var jsonivers = require('jsonivers');
var data = {foo:"bar", some:"other"};
jsonivers.fs.writeHumanJsonFile('./path/to/file.json', data, function(err){
	if(err) throw err;
});
```