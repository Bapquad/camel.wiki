> *Manipulating the direct light.*

**Note:** This class extends from [`Light`](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BLight%5D).

**Parameters**
* `x:number` - The position x-coordinate of direct light. Required
* `y:number` - The position y-coordinate of direct light. Required
* `z:number` - The position z-coordinate of direct light. Required

**Return**

Returns the new `DirectLight` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let light = new Camel.DirectLight(0.0, 5.0, 5.0);

// Print the point light
console.log(light);
```
***
### Properties
#### `type`
Holds the `CAMEL_LIGHT_DIRECT` constant which specifies the direct light type.

**Value**

The `CAMEL_LIGHT_DIRECT` constant.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let light = new Camel.DirectLight(128.0, 128.0, 128.0);

// Print the point light
console.log(light.type);
```
***
### Methods
#### `ToString`
Retrieves the class name.

**Parameter**
* Has no parameter.

**Return**

Returns the string.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let light = new Camem.DirectLight(0.0, 5.0, 5.0);

// Print the class name
console.log(light.ToString());
```
Using as static method.
```javascript
import {Camel} from '@bapquad/camel'

// Print the class name
console.log(Camel.DirectLight.ToString());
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

let light = new Camem.DirectLight(0.0, 5.0, 5.0);

// Print the class name
console.log(light.InstanceOf());
```