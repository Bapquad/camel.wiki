> *Contains the members and methods manipulate the 3D model.*

**Note:** This class extends from [`Particle`](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BParticle%5D)

**Parameter**
* `asset:object` - The asset of 3D model. Required

**Return**

Returns the new `Model` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'
...

let model = new Camel.Model(aMgr.GetAsset("dragon.json"));

// Prine the model
console.log(model);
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

let model = new Camel.Model(aMgr.GetAsset("dragon.json"));

// Print the class name
console.log(model.ToString());
```
Using the static method.
```javascript
import {Camel} from '@bapquad/camel'

// Print the class name
console.log(Camel.Model.ToString());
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

let model = new Camel.Model(aMgr.GetAsset("dragon.json"));

// Print the class name
console.log(model.InstanceOf());
```