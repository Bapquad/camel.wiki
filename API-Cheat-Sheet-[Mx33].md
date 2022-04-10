> *Contains the members and methods calculate 3x3 matrix.*

**Parameters**
* `x1:number` - The x1 component of the matrix. Required
* `y1:number` - The y1 component of the matrix. Required
* `z1:number` - The z1 component of the matrix. Required
* `x2:number` - The x2 component of the matrix. Required
* `y2:number` - The y2 component of the matrix. Required
* `z2:number` - The z2 component of the matrix. Required
* `x3:number` - The x3 component of the matrix. Required
* `y3:number` - The y3 component of the matrix. Required
* `z3:number` - The z3 component of the matrix. Required

**Return**

Returns new `Mx33` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx33(
  1.0, 2.0, 3.0, 
  3.0, 2.0, 1.0, 
  1.0, 2.0, 2.0
);

// Print the matrix
console.log(mx.mat);
```
***
### Properties
#### `mat`
Holds the `Float32Array(9)` data.

**Value**

The `Float32Array(9)` data.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx33(
  1.0, 1.5, 2.0, 
  1.0, 1.0, 2.5, 
  1.0, 1.5, 2.0 
);

// Print the matrix
console.log(mx.mat);
```
***
### Methods
#### `LoadMXFloat`
Retrieves the `Float32Array(9)` data.

**Parameter**
* Has no parameter.

**Return**

Returns the `Float32Array(9)` data.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx33(
  1.0, 1.5, 2.0, 
  1.0, 1.0, 2.5, 
  1.0, 1.5, 2.0 
);

// Print the matrix
console.log(mx.LoadMXFloat());
```
***
#### `SetMatrix`
Set matrix data.

**Parameters**
* `x1:number` - The x1 component of the matrix. Required
* `y1:number` - The y1 component of the matrix. Required
* `z1:number` - The z1 component of the matrix. Required
* `x2:number` - The x2 component of the matrix. Required
* `y2:number` - The y2 component of the matrix. Required
* `z2:number` - The z2 component of the matrix. Required
* `x3:number` - The x3 component of the matrix. Required
* `y3:number` - The y3 component of the matrix. Required
* `z3:number` - The z3 component of the matrix. Required

**Return**

Returns the self `Mx33` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx33(
  1.0, 1.5, 2.0, 
  1.0, 1.0, 2.5, 
  1.0, 1.5, 2.0 
);

mx.SetMatrix(
  1.0, 1.5, 2.0, 
  1.0, 1.0, 2.5, 
  1.0, 1.5, 2.0 
);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Clone`
Duplicates the 3x3 matrix instance object.

**Parameter**
* `mx33:object` - The target object has cloned by. Unless it had set, it uses self matrix object. Optional

**Return**

Return the new `Mx33` instance object, or If set the target matrix, it's return the self `Mx33` matrix instead of.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx33(
  1.0, 1.5, 2.0, 
  1.0, 1.0, 2.5,
  1.0, 1.5, 2.0 
);
let m1 = mx.Clone();

// Print the matrix
console.log(m1.LoadMxFloat());
```
***
#### `Identity`
Sets 3x3 matrix value to identity 3x3 matrix.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Mx33` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx33( 
  1.0, 1.5, 2.0,
  1.0, 1.0, 2.5, 
  1.0, 1.5, 2.0 
);
mx.Identity();

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Transpose`
Transposes the value of 3x3 matrix object.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Mx33` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx33(
  1.0, 1.5, 2.0,
  1.0, 1.0, 2.5,
  1.0, 1.5, 2.0 
);
mx.Transpose();

// Print the matrix
concole.log(mx.LoadMxFloat());
```
***
#### `Invert`
Inverts the value of 3x3 matrix object.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Mx33` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx33(
  1.0, 1.5, 2.0,
  1.0, 1.0, 2.5,
  1.0, 1.5, 2.0 
);
mx.Invert();

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Adjoint`
Calculates the adjugate of a 3x3 matrix object.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Mx33` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx33( 
  1.0, 1.5, 2.0, 
  1.0, 1.0, 2.5, 
  1.0, 1.5, 2.0 
);
mx.Adjoint();

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Determinant`
Calculates the determinant of a 3x3 matrix object.

**Parameter**
* Has no parameter.

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx33(
  1.0, 1.5, 2.0,
  1.0, 1.0, 2.5,
  1.0, 1.5, 2.0 
);

// Print the result
console.log(mx.Determinant());
```
***
#### `Multiply`
Multiplies the self 3x3 matrix with an another 3x3 matrix.

**Parameter**
* `mx33:object` - The target matrix is multiplied by. Required

**Return**

Returns the self `Mx33` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let m1 = new Camel.Mx33( 
  1.0, 1.5, 2.0, 
  1.0, 1.0, 2.5, 
  1.0, 1.5, 1.0 
);

let m2 = new Camel.Mx33(
  1.0, 1.5, 2.0,
  1.0, 1.0, 2.5,
  1.0, 1.5, 2.0 
);

m1.Multiply(m2);

// Print the matrix
console.log(m1.LoadMxFloat());
```
***
#### `Translate`
Translates the self 3x3 matrix by the dimension in the given 2D vector.

**Parameter**
* `vector:object` - The 2D vector object presents the translating dimension. Required

**Return**

Returns the self `Mx33` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx33(
  1.0, 1.5, 2.0,
  1.0, 1.0, 2.5,
  1.0, 1.5, 2.0 
);
let v = new Camel.Vec2(1.0, 1.5);
mx.Translate(v);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Rotate`
Rotates the self 3x3 matrix with the given angle.

**Parameter**
* `angle:number` - The angle has rotated. Required

**Return**

Returns the self `Mx33` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx33(
  1.0, 1.5, 2.0,
  1.0, 1.0, 2.5,
  1.0, 1.5, 2.0 
);
mx.Rotate(60.0);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Scale`
Scales the self 3x3 matrix by the dimension in the given 2D vector.

**Parameter**
* `vector:vec2` - The 2D vector object presents the scaling dimension. Required

**Return**

Returns the self `Mx33` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx33(
  1.0, 1.5, 2.0,
  1.0, 1.0, 2.5,
  1.0, 1.5, 1.0 
);
let vec = new Camel.Vec2(1.0, 1.5);
mx.Scale(vec);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `FromTranslation`
Translates the 3x3 matrix from a given 2D vector.

This is equivalent to (but much faster than): `Camel.Mx33.prototype.Identity` and `Camel.Mx33.prototype.Translate`.

**Parameter**
* `vector:object` - The 2D vector object has translated. Required

**Return**

Returns the self `Mx33` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx33(
  1.0, 1.5, 2.0,
  1.0, 1.0, 2.5,
  1.0, 1.5, 1.0 
);
let v = new Camel.Vec2(1.0, 1.5);
mx.FromTranslation(v);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `FromRotation`
Rotates 3x3 matrix from a given angle.

This is equivalent to (but much faster than): `Camel.Mx33.prototype.Identity` and `Camel.Mx33.prototype.Rotate`.

**Parameter**
* `angle:number` - The angle is rotated. Required

**Return**

Returns the self `Mx33` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx33(
  1.0, 1.5, 2.0,
  1.0, 1.0, 2.5,
  1.0, 1.5, 2.0 
);
mx.FromRotation(45.0);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `FromScaling`
Scaling the 3x3 matrix from a given 2D vector.

This is equivalent to (but much faster than): `Camel.Mx33.prototype.Identity` and `Camel.Mx33.prototype.Scale`.

**Parameter**
* `vector:object` - The 2D vector object has scaled. Required

**Return**

Returns the self `Mx33` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx33(
  1.0, 1.5, 2.0,
  1.0, 1.0, 2.5,
  1.0, 1.5, 2.0 
);
let vec = new Camel.Vec2(1.0, 1.5);
mx.FromScaling(v);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `FromMat2d`
Copies the matrix value from 2x3 matrix object to the self 3x3 matrix object.

**Parameter**
* `mx23:object` - The matrix object is copied. Required

**Return**

Returns the self `Mx33` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let m1 = new Camel.Mx33(
  1.0, 1.5, 2.0,
  1.0, 1.0, 2.5,
  1.0, 1.5, 1.0 
);
let m2 = new Camel.Mx23(
  1.0, 1.5, 1.0,
  1.5, 1.0, 1.5 
);
m1.FromMat2d(m2);

// Print the matrix
console.log(m1.LoadMxFloat());
```
***
#### `FromQuat`
Computing a 3x3 matrix object from a given quaternion.

**Parameter**
* `quat:object` - The quaternion object is computed. Required

**Return**

Returns the self `Mx33` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx33(
  1.0, 1.5, 2.0,
  1.0, 1.0, 2.5,
  1.0, 1.5, 1.0 
);
let q = new Camel.Quat(1.0, 1.5, 1.0, 1.0);
mx.FromQuat(q);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `NormalFromMat4`
Computing a normal 3x3 matrix object from a given 4x4 matrix object.

**Parameter**
* `mx44:object` - The 4x4 matrix object is computed with. Required

**Return**

Returns the self `Mx33` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let m1 = new Camel.Mx33(
  1.0, 1.5, 2.0,
  1.0, 1.0, 2.5,
  1.0, 1.5, 2.0 
);
let m2 = new Camel.Mx44(
  1.0, 1.5, 1.0, 1.5,
  1.0, 1.5, 1.0, 1.5,
  1.0, 1.5, 1.0, 1.5,
  1.0, 1.5, 1.0, 1.5 
);
m1.NormalFromMat4(m2);

// Print the matrix
console.log(m1.LoadMxFloat());
```
***
#### `Frob`
Calculates the Frobenius norm of 3x3 matrix object.

**Parameter**
* Has no parameter.

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx33(
  1.0, 1.5, 2.0,
  1.0, 1.0, 2.5,
  1.0, 1.5, 2.0 
);

// Print the frob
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

let mx = new Camel.Mx33(
  1.0, 1.5, 2.0,
  1.0, 1.0, 2.5,
  1.0, 1.5, 2.0 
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

let mx = new Camel.Mx33(
  1.0, 1.5, 2.0,
  1.0, 1.0, 2.5,
  1.0, 1.5, 2.0 
);

// Print the class name
console.log(mx.InstanceOf());
```