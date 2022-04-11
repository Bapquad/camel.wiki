> *Contains the members and methods calculate orthographic and 4x4 matrix.*

**Parameter**
* `left:number` - The left view of scene. Required
* `top:number` - The top view of scene. Required
* `right:number` - The right view of scene. Required
* `bottom:number` - The bottom view of scene. Required
* `nearest:number` - The front view of scene. Required
* `furthest:number` - The back view of scene. Required

**Return**

Returns new `Orthographic` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let o = new Camel.Orthographic(0.0, 0.0, 640.0, 480.0, 1.0, 1000.0);

// Print the ortho
console.log(o.LoadMxFloat());
```
***
### Properties
#### `mat`
Holds the `Float32Array(16)` data.

**Value**

The `Float32Array(16)` data.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let o = new Camel.Orthographic(
  0.0, 0.0,
  640.0, 480.0, 
  1.0, 1000.0
);

// Print the orthographic
console.log(o.mat);
```
***
### Methods
#### `LoadMXFloat`
Retrieves the `Float32Array(16)` data.

**Parameter**
* Has no parameter.

**Return**

Returns the `Float32Array(16)` data.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let o = new Camel.Orthographic(
  0.0, 0.0,
  640.0, 480.0,
  1.0, 1000.0 
);

// Print the orthographic
console.log(o.LoadMXFloat());
```
***
#### `Integrate`
Generates the `Float32Array(16)` value by integrating the given parameters.

**Parameter**
* `left:number` - The left view of scene. Required
* `top:number` - The top view of scene. Required
* `right:number` - The right view of scene. Required
* `bottom:number` - The bottom view of scene. Required
* `nearest:number` - The front view of scene. Required
* `furthest:number` - The back view of scene. Required

**Return**

Returns the self `Orthographic` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let o = new Camel.Orthographic(0.0, 0.0, 640.0, 480.0, 1.0, 1000.0);
o.Integrate(0.0, 0.0, 640.0, 480.0, 1.0, 1000.0);

// Print the orthographic
console.log(o.LoadMxFloat());
```
***
#### `Initialize`
Generates the `Float32Array(16)` value by integrating the given parameters.

**Parameters**
* `left:number` - The left view of scene. Required
* `top:number` - The top view of scene. Required
* `right:number` - The right view of scene. Required
* `bottom:number` - The bottom view of scene. Required
* `nearest:number` - The front view of scene. Required
* `furthest:number` - The back view of scene. Required

**Return**

Returns the self `Orthographic` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let o = new Camel.Orthographic(0.0, 0.0, 640.0, 480.0, 1.0, 1000.0);
o.Initialize(0.0, 0.0, 640.0, 480.0, 1.0, 1000.0);

// Print the orthographic
console.log(o.LoadMxFloat());
```
***
#### `Set`
Generates the `Float32Array(16)` data by integrating the given parameters.

**Parameters**
* `left:number` - The left view of scene. Required
* `top:number` - The top view of scene. Required
* `right:number` - The right view of scene. Required
* `bottom:number` - The bottom view of scene. Required
* `nearest:number` - The front view of scene. Required
* `furthest:number` - The back view of scene. Required

**Return**

Returns the self `Orthographic` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let o = new Camel.Orthographic(0.0, 0.0, 640.0, 480.0, 1.0, 1000.0);
o.Set(0.0, 0.0, 640.0, 480.0, 1.0, 1000.0);

// Print the orthographic
console.log(o.LoadMxFloat());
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

let o = new Camel.Orthographic(0.0, 0.0, 640.0, 480.0, 1.0, 1000.0);

// Print the class name
console.log(o.ToString());
```
Using as static method.
```javascript
import {Camel} from '@bapquad/camel'

// Print the class name
console.log(Camel.Orthographic.ToString());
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

let o = new Camel.Orthographic(0.0, 0.0, 640.0, 480.0, 1.0, 1000.0);

// Print the class name
console.log(o.InstanceOf());
```