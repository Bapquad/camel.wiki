> *Contains the members and methods work with AJAX request.*

**Parameter**
* Has no parameter.

**Return**

Returns new `GetHttpRequest` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let req = new Camel.GetHttpRequest();

// Print the request
console.log(req);
```
***
### Methods
#### `addEventListener`
Adds an event handle callback.

**Parameter**
* `eventType:string` - The event type string. Required
* `handle:function` - The event handle callback function. Required
* `captured:boolean` - The trace flag. Default value is false. Optional

It have two event types includes `'ready'` and `'error'`.
* `"error"` - event type fires when the request meet an error.
* `"ready"` - event type fires when the request is successful.

**Return**

Returns the void value.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let req = new Camel.GetHttpRequest();
req.addEventListener("ready", function()
{
    console.log("Request is OK!");
});
```
***
#### `GetXHR`
Retrieves the `XmlHttpRequest` object.

**Parameter**
* Has no parameter.

**Return**

Returns the `XmlHttpRequest` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let req = new Camel.GetHttpRequest();
req.addEventListener("ready", function() 
{
  console.log("Request is OK!");
});

// Get XmlHttpRequest object.
console.log(req.GetXHR());
```
***
#### `Url`
Sets the request URL.

**Parameter**
* `point:string` - The end-point address is requested. Required

**Return**

Returns the self `GetHttpRequest` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let req = new Camel.GetHttpRequest();
req.Url("http://example.com/products.json");

// Print the xhr object
console.log(req.GetXHR());
```
***
#### `ToString`
Retrieves the class name.

**Parameter**
* Has no parameter.

**Return**

Returns the string.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let req = new Camel.GetHttpRequest();

// Print the class name
console.log(req.ToString());
```
Using as static method.
```javascript
import {Camel} from '@bapquad/camel'

// Print the class name
console.log(Camel.GetHttpRequest.ToString());
```
***
#### `InstanceOf`
Retrieves the class name.

**Parameter**
* Has no parameter.

**Return**

Returns the string.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let req = new Camel.GetHttpRequest();

// Print the class name
console.log(req.InstanceOf());
```