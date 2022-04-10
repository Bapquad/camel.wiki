> *Contains the members and methods calculate 4x4 matrix.*

**Parameters**
* `x1:number` - The x1 component of the matrix. Required
* `y1:number` - The y1 component of the matrix. Required
* `z1:number` - The z1 component of the matrix. Required
* `w1:number` - The w1 component of the matrix. Required
* `x2:number` - The x2 component of the matrix. Required
* `y2:number` - The y2 component of the matrix. Required
* `z2:number` - The z2 component of the matrix. Required
* `w2:number` - The w2 component of the matrix. Required
* `x3:number` - The x3 component of the matrix. Required
* `y3:number` - The y3 component of the matrix. Required
* `z3:number` - The z3 component of the matrix. Required
* `w3:number` - The w3 component of the matrix. Required
* `x4:number` - The x4 component of the matrix. Required
* `y4:number` - The y4 component of the matrix. Required
* `z4:number` - The z4 component of the matrix. Required
* `w4:number` - The w3 component of the matrix. Required

**Return**

Returns the new `Mx44` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 2.0, 3.0, 1.0, 
  4.0, 1.0, 2.0, 1.0, 
  1.0, 2.0, 1.0, 1.0, 
  4.0, 3.0, 2.0, 1.0
);

// Print the matrix
console.log(mx.mat);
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

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0, 
  1.0, 1.0, 1.0, 1.0, 
  2.0, 2.5, 1.0, 1.0, 
  2.0, 1.0, 1.5, 1.0 
);

// Print the matrix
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

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0, 
  1.0, 1.0, 1.0, 1.0, 
  2.0, 2.5, 1.0, 1.0, 
  2.0, 1.0, 1.5, 1.0 
);

// Print the matrix
console.log(mx.LoadMXFloat());
```
***
#### `SetMatrix`
Sets 4x4 matrix data.

**Parameters**
* `x1:number` - The x1 component of the matrix. Required
* `y1:number` - The y1 component of the matrix. Required
* `z1:number` - The z1 component of the matrix. Required
* `w1:number` - The w1 component of the matrix. Required
* `x2:number` - The x2 component of the matrix. Required
* `y2:number` - The y2 component of the matrix. Required
* `z2:number` - The z2 component of the matrix. Required
* `w2:number` - The w2 component of the matrix. Required
* `x3:number` - The x3 component of the matrix. Required
* `y3:number` - The y3 component of the matrix. Required
* `z3:number` - The z3 component of the matrix. Required
* `w3:number` - The w3 component of the matrix. Required
* `x4:number` - The x4 component of the matrix. Required
* `y4:number` - The y4 component of the matrix. Required
* `z4:number` - The z4 component of the matrix. Required
* `w4:number` - The w3 component of the matrix. Required

**Return**

Returns the self `Mx44` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 1.0, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0, 
  2.0, 1.0, 1.5, 1.0 
);
mx.SetMatrix(
  1.0, 1.5, 2.5, 1.0, 
  1.0, 1.0, 1.0, 1.0, 
  2.0, 2.5, 1.0, 1.0, 
  2.0, 1.0, 3.5, 1.0 
);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Clone`
Duplicates the 4x4 matrix instance object.

**Parameter**
* `output:object` - The 4x4 matrix instance object has duplicated by. Unless it has been set, it uses the self 4x4 matrix instance object. Optional

**Return**

Returns the new `Mx44` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 1.5, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 1.0 
);
let c = mx.Clone();

// Print the cloned matrix
console.log(c.LoadMxFloat());
```
***
#### `Identity`
Sets the 4x4 matrix value to identity 4x4 matrix value.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Mx44` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 1.0, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 1.0 
);
mx.Identity();

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Transpose`
Transposes the value of the 4x4 matrix instance object.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Mx44` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 1.0, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 1.0 
);

mx.Transpose();

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Invert`
Inverts the value of the 4x4 matrix instance object.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Mx44` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 2.5, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 2.0 
);
mx.Invert();

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Adjoint`
Calculates the adjugate of the 4x4 matrix instance object.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Mx44` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 2.5, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 2.0 
);
mx.Adjoint();

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Determinant`
Calculates the determinant of the 4x4 matrix instance object.

**Parameter**
* Has no parameter.

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 1.0, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 1.0 
);

// Print the result
console.log(mx.Determinant());
```
***
#### `Multiply`
Multiples the self 4x4 matrix object with an another 4x4 matrix object.

**Parameter**
* `mx44:object` - The 4x4 matrix instance object has multiplied. Required

**Return**

Returns the self `Mx44` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let m1 = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 2.5, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 2.0 
);
let m2 = new Camel.Mx44(
  1.0, 2.5, 2.0, 1.0,
  1.0, 1.0, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 3.5, 1.0 
);
m1.Multiply(m2);

// Print the matrix
console.log(m1.LoadMxFloat());
```
***
#### `Translate`
Translates the self 4x4 matrix by the dimension in the given 3D vector.

**Parameter**
* `vector:vec3` - The 3D vector object has translated. Required

**Return**

Returns the self `Mx44` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 1.0, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 1.0 
);
let v = new Camel.Vec3(3.0, 1.5, 2.0);
mx.Translate(v);

// Print the matrix
console.log(v.LoadMxFloat());
```
***
#### `Scale`
Scales the self 4x4 matrix by the dimension in the given 3D vector.

**Parameter**
* `vector:vec3` - The 3D vector object has scaled. Required

**Return**

Returns the self `Mx44` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 1.0, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 1.0 
);
let v = new Camel.Vec3(3.0, 1.5, 2.0);
mx.Scale(v);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Rotate`
Rotates the self 4x4 matrix by the given angle and axis.

**Parameters**
* `angle:number` - The angle is rotated. Required
* `axis:vec3` - The rotation axis. Required

**Return**

Returns the self `Mx44` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 2.5, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 2.0 
);
let axis = new Camel.Vec3(1.0, 0.0, 0.0);
mx.Rotate(60.0, asix);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `RotateX`
Rotates the self 4x4 matrix by the given angle on x-axis.

**Parameter**
* `angle:number` - The angle is rotated. Required

**Return**

Returns the self `Mx44` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 1.0, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 1.0 
);
mx.RotateX(60.0);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `RotateY`
Rotates the self 4x4 matrix by the given angle on y-axis.

**Parameter**
* `angle:number` - The angle is rotated. Required

**Return**

Returns the self `Mx44` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0, 
  1.0, 2.5, 1.0, 1.0, 
  2.0, 1.0, 1.0, 1.0, 
  2.0, 1.0, 1.5, 1.0 
);
mx.RotateY(60.0);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `RotateZ`
Rotates the self 4x4 matrix by the given angle on z-axis.

**Parameter**
* `angle:number` - The angle is rotated. Required

**Return**

Returns the self `Mx44` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 2.5, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 2.0 
);
mx.RotateZ(60.0);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `FromTranslation`
Translates the 4x4 matrix from a tranlation vector.

This is equivalent to (but much faster than): `Camel.Mx44.prototype.Identity` and `Camel.Mx44.prototype.Translate`.

**Parameter**
* `vector:vec3` - The 3D vector is translated. Required

**Return**

Returns the self `Mx44` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 1.0, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 1.0
);
let v = new Camel.Vec3(3.0, 1.5, 2.0);
mx.FromTranslation(v);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `FromScaling`
Scales the 4x4 matrix from a scale vector.

This is equivalent to (but much faster than): `Camel.Mx44.prototype.Identity` and `Camel.Mx44.prototype.Scale`.

**Parameter**
* `vector:vec3` - The 3D vector is scaled. Required

**Return**

Returns the self `Mx44` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 1.0, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 1.0 
);
let v = new Camel.Vec3(3.0, 1.5, 2.0);
mx.FromScaling(v);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `FromRotation`
Rotates the 4x4 matrix from a given angle.

This is equivalent to (but much faster than): `Camel.Mx44.prototype.Identity` and `Camel.Mx44.prototype.Rotate`.

**Parameters**
* `angle:number` - The angle is rotated. Required
* `vector:vec3` - The rotation axis. Required

**Return**

Returns the self `Mx44` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 1.0, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 1.0 
);
let v = new Camel.Vec3(1.0, 0.0, 0.0);
mx.FromRotation(60.0, v);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `FromXRotation`
Rotates the 4x4 matrix from a given angle on x-axis.

This is equivalent to (but much faster than): `Camel.Mx44.prototype.Identity` and `Camel.Mx44.prototype.RotateX`.

**Parameter**
* `angle:number` - The angle is rotated. Required

**Return**

Returns the self `Mx44` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 1.0, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 1.0 
);
mx.FromXRotation(60.0);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `FromYRotation`
Rotates the 4x4 matrix from a given angle on y-axis.

This is equivalent to (but much faster than): `Camel.Mx44.prototype.Identity` and `Camel.Mx44.prototype.RotateY`.

**Parameter**
* `angle:number` - The angle is rotated. Required

**Return**

Returns the self `Mx44` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 1.0, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 1.0 
);
mx.FromYRotation(60.0);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `FromZRotation`
Rotates the 4x4 matrix from a given angle on z-axis.

This is equivalent to (but much faster than): `Camel.Mx44.prototype.Identity` and `Camel.Mx44.prototype.RotateZ`.

**Parameter**
* `angle:number` - The angle is rotated. Required

**Return**

Returns the self `Mx44` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 1.0, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 1.0 
);
mx.FromZRotation(60.0);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `FromQuat`
Calculates the 4x4 matrix from a given quaternion.

**Parameter**
* `quat:object` - The quaternion object for computing. Required

**Return**

Returns the self `Mx44` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 1.0, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 1.0 
);
let q = new Camel.Quat(1.0, 0.0, 0.0, 0.0);
mx.FromQuat(q);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `FromRotationTranslation`
Transforms the 4x4 matrix from a rotation quaternion and translation vector.

**Parameter**
* `quat:object` - The quaternion object for rotation.Required
* `vector:vec3` - The 3D vector object is translated. Required

**Return**

Returns the self `Mx44` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 2.5, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 1.0 
);
let v = new Camel.Vec3(1.0, 0.0, 0.0);
let q = new Camel.Quat(1.0, 0.0, 0.0, 0.0);
mx.FromRotationTranslation(q, v);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `FromRotationTranslationScale`
Transforms the 4x4 matrix from a rotation quaternion, translation vector and scaling vector.

**Parameters**
* `quat:object` - The quaternion object for rotation. Required
* `translate:vec3` - The 3D vector object is translated. Required
* `scale:vec3` - The 3D vector object is scaled. Required

**Return**

Returns the self `Mx44` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 1.0, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 1.0 
);
let v = new Camel.Vec3(1.0, 0.0, 0.0);
let s = new Camel.Vec3(1.0, 0.5, 1.0);
let q = new Camel.Quat(1.0, 0.0, 0.0, 0.0);
mx.FromRotationTranslationScale(q, v, s);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `FromRotationTranslationScaleOrigin`
Transforms the 4x4 matrix from a rotation quaternion, translation vector and scaling vector with origin.

**Parameter**
* `quat:object` - The quaternion object for rotation. Required
* `translate:vec3` - The 3D vector is translated. Required
* `scale:vec3` - The 3D vector is scaled. Required
* `origin:vec3` - The origin position. Required

**Return**

Returns the self `Mx44` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 2.5, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 2.0 
);
let v = new Camel.Vec3(1.0, 0.0, 0.0);
let s = new Camel.Vec3(1.0, 0.5, 1.0);
let o = new Camel.Vec3(0.0, 0.0, 0.0);
let q = new Camel.Quat(1.0, 0.0, 0.0, 0.0);
mx.FromRotationTranslationScaleOrigin(q, v, s, o);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Frustum`
Generates out a Frustum matrix with the given bound.

**Parameters**
* `left:number` - The left of the bounder. Required
* `right:number` - The right of the bounder. Required
* `bottom:number` - The bottom of the bounder. Required
* `top:number` - The top of the bounder. Required
* `nearest:number` - The front of the bounder. Required
* `furthest:number` - The back of the bounder. Required

**Return**

Returns the new `Mx44` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 1.0, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 1.0 
);
let out = mx.Frustum(1.1, 2.1, 4.1, 0.0, 2.1, 4.1);

// Print the output
console.lcg(out.LoadMxFloat());
```
***
#### `ToFrustum`
Calculates the 4x4 matrix to Frustum matrix with the given bound.

**Parameters**
* `left:number` - The left of the bounder. Required
* `right:number` - The right of the bounder. Required
* `bottom:number` - The bottom of the bounder. Required
* `top:number` - The top of the bounder. Required
* `nearest:number` - The front of the bounder. Required
* `furthest:number` - The back of the bounder. Required

**Return**

Returns the self `Mx44` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 1.0, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 1.0 
);
mx.ToFrustum(1.0, 2.0, 4.0, 0.0, 2.0, 4.0);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Frob`
Calculates the Frobenius norm of the 4x4 matrix instance object.

**Parameter**
* Has no parameter.

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 1.0, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 1.0 
);

// Print the result
console.log(mx.Frob());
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

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 1.0, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 1.0 
);

// Print the class name
console.log(mx.ToString());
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

let mx = new Camel.Mx44(
  1.0, 1.5, 2.0, 1.0,
  1.0, 1.0, 1.0, 1.0,
  2.0, 2.5, 1.0, 1.0,
  2.0, 1.0, 1.5, 1.0 
);

// Print the class name
console.log(mx.InstanceOf());
```