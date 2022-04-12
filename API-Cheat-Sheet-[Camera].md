> *Contains the members and methods manipulate the camera.*

**Parameters**
* `eye:vec3` - The eye position vector. Required
* `look:vec3` - The look direction vector. Required
* `up:vec3` - The up direction vector. Required

**Return**

Returns new `Camera` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let e = new Camel.Vec3(0.0, 2.0, 0.0);
let l = new Camel.Vec3(0.0, 2.0, 6.0);
let u = new Camel.Vec3(0.0, 1.0, 0.0);
let cam = new Camel.Camera(e, l, u);

// Print the camera
console.log(cam.mat);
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

let e = new Camel.Vec3(0.0, 2.0, 0.0);
let l = new Camel.Vec3(0.0, 2.0, 6.0);
let u = new Camel.Vec3(0.0, 1.0, 0.0);
let cam = new Camel.Camera(e, l, u);

// Print the camera
console.log(cam.mat);
```
***
#### `eye`
Holds the eye position of the camera.

**Value**

The 3D vector.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

// Create a camera.
let e = new Camel.Vec3(0.0, 4.0, 10.0);
let l = new Camel.Vec3(0.0, 2.0, 0.0);
let u = new Camel.Vec3(0.0, 1.0, 0.0);
let c = new Camel.Camera(e, l, u);

// Print the eye position
console.log(c.eye);
```
***
#### `look`
Holds the look direction of camera.

**Value**

The 3D vector.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

// Create a camera.
let e = new Camel.Vec3(0.0, 4.0, 10.0);
let l = new Camel.Vec3(0.0, 2.0, 0.0);
let u = new Camel.Vec3(0.0, 1.0, 0.0);
let c = new Camel.Camera(e, l, u);

// Print the look direction
console.log(c.look);
```
***
#### `up`
Holds the up direction of camera.

**Value**

The 3D vector.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

// Create a camera.
let e = new Camel.Vec3(0.0, 4.0, 10.0);
let l = new Camel.Vec3(0.0, 2.0, 0.0);
let u = new Camel.Vec3(0.0, 1.0, 0.0);
let c = new Camel.Camera(e, l, u);

// Print the up direction
console.log(c.up);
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

let e = new Camel.Vec3(0.0, 2.0, 0.0);
let l = new Camel.Vec3(0.0, 2.0, 6.0);
let u = new Camel.Vec3(0.0, 1.0, 0.0);
let cam = new Camel.Camera(e, l, u);

// Print the camera
console.log(cam.LoadMXFloat());
```
***
#### `Identity`
Sets the 4x4 matrix value to identity 4x4 matrix value.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Camera` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let e = new Camel.Vec3(0.0, 2.0, 0.0);
let l = new Camel.Vec3(0.0, 2.0, 6.0);
let u = new Camel.Vec3(0.0, 1.0, 0.0);
let cam = new Camel.Camera(e, l, u);
cam.Identity();

// Print the camera
console.log(cam.LoadMxFloat());
```
***
#### `Integrate`
Computes and generates the `Float32Array(16)` value for camera instance object.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Camera` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let e = new Camel.Vec3(0.0, 2.0, 0.0);
let l = new Camel.Vec3(0.0, 2.0, 6.0);
let u = new Camel.Vec3(0.0, 1.0, 0.0);
let cam = new Camel.Camera(e, l, u);
cam.Integrate();

// Print the camera
console.log(cam.LoadMxFloat());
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

let e = new Camel.Vec3(0.0, 2.0, 0.0);
let l = new Camel.Vec3(0.0, 2.0, 6.0);
let u = new Camel.Vec3(0.0, 1.0, 0.0);
let cam = new Camel.Camera(e, l, u);

// Print the class name
console.log(cam.ToString());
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

let e = new Camel.Vec3(0.0, 2.0, 0.0);
let l = new Camel.Vec3(0.0, 2.0, 6.0);
let u = new Camel.Vec3(0.0, 1.0, 0.0);
let cam = new Camel.Camera(e, l, u);

// Print the class name
console.log(cam.InstanceOf());
```