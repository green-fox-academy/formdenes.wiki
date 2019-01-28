# JS Page

## Table of content
* [Errors](*errors)
* [File handeling](#reading-and-writing-files)

## Errors
* Syntax errors
  * Unexpected token
* Reference error
  * nod defined
* Type error
  * not a function
* Logic error
  * no error

### Try, catch, finally, throw
#### Simple demostration
```javascript
try{
  console.log('Start of try runs');
  unicycle;
  console.log('End of try runs -- never reached');
} catch(err_ {
  console.log('Error has occured: ' + err.stack); //.stack is not always supported
} finally 
  console.log('this is always run');
}
console.log('...Then the execution continues');
```
#### Simple demonstration of throw
```javascript
let json = '{"age": 3- }';
try{
  let user = JSON.parse(json);
  if (!user.name) {
    throw new SyntxError("Incomplete data: no name");
  }
  console.log(user.name);
} catch(e){
  console.log( "JSON Error: " + e ); //e.name gives the name error back
}
```
## Reading and writing files
### Syncronus mode
This mode will block the flow of the code, until its done.
```javascript
var fs = require('fs');

//This will read the file syncronusly, used utf8 encoding
var readMe fs.eadFileSync('../dir/file.txt', 'utf8'); 

//This will write the context of readMe to the file syncronusly
fs.writeFileSync('../dir/writeMe.txt', readMe); 

```
### Asyncronus mode

```javascript
var fs = require('fs');

fs.eadFile('../dir/file.txt', 'utf8', function(err, data){   //The function is the callback function
  fs.writeFile('../dir/writeMe.txt', data); //This will only write the data, if the file is fully read
});

//The codes here would run while doing the reading and writing above

```


[Top](#table-of-content)