> *Contains the members and methods manipulate the material.*

**Note:** This class extends from [`Color`](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BColor%5D).

**Parameter**
* Has no parameter.

**Return**

Returns new `Material` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'
...
let mat = new Camel.Material();
mat.SetDiffuseMap(engine.GetTexture(aMgr.GetAsset("images/fish.png")));
console.log(mat);
```
***
### Properties
#### `map`
Holds the object contains the texture mapping.

**Value**

The object.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mat = new Camel.Material();

// Print the texture map
console.log(mat.map);
```
***
### Methods
#### `SetDiffuseMap`
Sets diffuse texture mapping to the material.

**Parameters**
* `map:object` - The texture mapping. Required

**Return**

Returns the self `Material` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'
...

let mat = new Camel.Material();
mat.SetDiffuseMap(engine.GetTexture(aMgr.GetAsset("img/tex001.png"));
console.log(mat.map.diffuse);
```
***
#### `SetAmbientMap`
Sets ambient texture mapping to the material.

**Parameter**
* `map:object` - The texture mapping. Required

**Return**

Returns the self `Material` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'
...

let mat = new Camel.Material();
mat.SetAmbientMap(engine.GetTexture(aMgr.GetAsset("img/tex001.png"));
console.log(mat.map.ambient);
```
***
#### `SetSpecularMap`
Sets specular texture mapping to the material.

**Parameter**
* `map:object` - The texture mapping. Required

**Return**

Returns the self `Material` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'
...

let mat = new Camel.Material();
mat.SetSpecularMap(engine.GetTexture(aMgr.GetAsset("img/tex001.png"));
console.log(mat.map.specular);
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

let mat = new Camel.Material();

// Print the class name
console.log(mat.ToString());
```
Using as static method.
```javascript
import {Camel} from '@bapquad/camel'

// Print the class name
console.log(Camel.Material.ToString());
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

let mat = new Camel.Material();

// Print the class name
console.log(mat.InstanceOf());
```