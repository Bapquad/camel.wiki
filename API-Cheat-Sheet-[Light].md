> *Manipulating the basic light.*

**Note:** This class is extended by [`Color`](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BColor%5D).

**Parameters**
* `x:number` - The position x-coordinate of the light. Required
* `y:number` - The position y-coordinate of the light. Required
* `z:number` - The position z-coordinate of the light. Required

**Return**

Returns new `Light` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let light = new Camem.Light(0.0, 5.0, 5.0);

// Print the light
console.log(light);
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

let light = new Camem.Light(0.0, 5.0, 5.0);

// Print the class name
console.log(light.ToString());
```
Using as static method.
```javascript
import {Camel} from '@bapquad/camel'

// Print the class name
console.log(Camel.Light.ToString());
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

let light = new Camem.Light(0.0, 5.0, 5.0);

// Print the class name
console.log(light.InstanceOf());
```