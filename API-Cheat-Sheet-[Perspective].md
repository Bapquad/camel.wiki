> *Contains the members and methods calculate the perspective of scene and 4x4 matrix too.*

**Parameters**
* `fov:number` - The angle of the field of view. Required
* `ratio:number` - The ratio between the width and height of perspective. Required
* `nearest:number` - The nearest view of perspective. Required
* `furthest:number` - The furthest view of perspective. Required

**Return**

Returns new `Perspective` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let perspective  = new Camel.Perspective(45.0, 1.0, 1.0, 100.0);

// Print the perspective
console.log(perspective);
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

let mx = new Camel.Perspective(45.0, 1.0, 1.0, 100.0);

// Print the perspective
console.log(mx.mat);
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

let p = new Camel.Perspective(45.0, 1.0, 1.0, 100.0);

// Print the perspective
console.log(p.LoadMXFloat());
```
***
#### `Integrate`
Generates the `Float32Array(16)` value by integrating the given parameters. fov, ratio, nearest, furthest.

**Parameters**
* `fov:number` - The angle of field of view. Required
* `ratio:number` - The ratio of the perspective size. Required
* `nearest:number` - The nearest view of perspective. Required
* `furthest:number` - The furthest view of perspective. Required

**Return**

Returns the self `Perspective` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let p = new Camel.Perspective(45.0, 1.0, 1.0, 100.0);
p.Integrate(35.0, 1.09, 1.0, 100.0);

// Print the perspective
console.log(p.LoadMxFloat());
```
***
#### `Initialize`
Generates the `Float32Array(16)` data by integrating the given parameters. fov, ratio, nearest, furthest.

**Parameters**
* `fov:number` - The angle of field of view. Required
* `ratio:number` - The ratio of the perspective size. Required
* `nearest:number` - The nearest view of perspective. Required
* `furthest:number` - The furthest view of perspective. Required

**Return**

Returns the self `Perspective` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let p = new Camel.Perspective(45.0, 1.0, 1.0, 100.0);
p.Initialize(35.0, 1.09, 1.0, 100.0);

// Print the perspective
console.log(p.LoadMxFloat());
```
***
#### `Set`
Generates the `Float32Array(16)` data by integrating the given parameters. fov, ratio, nearest, furthest.

**Parameters**
* `fov:number` - The angle of field of view. Required
* `ratio:number` - The ratio of the perspective size. Required
* `nearest:number` - The nearest view of perspective. Required
* `furthest:number` - The furthest view of perspective. Required

**Return**

Returns the self `Perspective` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let p = new Camel.Perspective(45.0, 1.0, 1.0, 100.0);
p.Set(35.0, 1.09, 1.0, 100.0);

// Print the matrix
console.log(p.LoadMxFloat());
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

let p = new Camel.Perspective(45.0, 1.0, 1.0, 100.0);

// Print the class name
console.log(p.ToString());
```
Using as static method.
```javascript
import {Camel} from '@bapquad/camel'

// Print the class name
console.log(Camel.Perspective.ToString());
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

let p = new Camel.Perspective(45.0, 1.0, 1.0, 100.0);

// Print the class name
console.log(p.InstanceOf());
```