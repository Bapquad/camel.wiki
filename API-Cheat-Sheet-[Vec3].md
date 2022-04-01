> *Contains the members and methods calculate vector3D.*

**Parameters**
* `x:number` - The vector x-coordinate. Required
* `y:number` - The vector y-coordinate. Required
* `z:number` - The vector z-coordinate. Required

**Return**

Returns the new `Vec3` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec3(10, 20, 30);

// Print the vector
console.log(v.vec);
```
***
### Properties
#### `vec`
Holds the `Float32Array(3)`.

**Value**

The `Float32Array` data.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec3(1.0, 2.0, 3.0);

// Print the vector
console.log(v.vec);
```
***
### Methods
#### `LoadVecFloat`
Retrieves the `Float32Array(3)` data.

**Parameter**
* Has no parameter.

**Return**

Returns the `Float32Array` data.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec3(1.0, 2.0, 3.0);

// Print the vector
console.log(v.LoadVecFloat());
```
***
#### `SetVector`
Sets the 3D vector.

**Parameters**
* `x:number` - The vector x-coordinate. Required
* `y:number` - The vector y-coordinate. Required
* `z:number` - The vector z-coordinate. Required

**Return**

Returns the self `Vec3` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec3(1.0, 2.0, 3.0);

// Set the new vector
v.SetVector(2.0, 3.0, 4.0);

// Print the vector
console.log(v.LoadVecFloat());
```
***
#### `Clone`
Duplicates the 3D vector.

**Parameter**
* Has no parameter.

**Return**

Returns the new `Vec3` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec3(1.0, 2.0, 3.0);
let v2 = v1.Clone();

// Print the cloned vector
console.log(v2.LoadVecFloat());
```
***
#### `Add`
Adds the 3D vector.

**Parameter**
* `vector:object` - The vector 3D vector is added. Required

**Return**

Returns the self `Vec3` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec3(1.0, 2.0, 3.0);
let v2 = new Camel.Vec3(1.0, 1.0, 1.0);
v1.Add(v2);

// Print the vector
console.log(v1.LoadVecFloat());
```
***
#### `Subtract`
Subtracts the 3D vector.

**Parameter**
* `vector:object` - The 3D vector is subtracted. Required

**Return**

Returns the self `Vec3` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec3(1.0, 2.0, 3.0);
let v2 = new Camel.Vec3(1.0, 1.0, 1.0);

// Subtract the vector
v1.Subtract(v2);

// Print the vector
console.log(v1.LoadVecFloat());
```
***
#### `Multiply`
Multiplies the 3D vector.

**Parameter**
* `vector:object` - The 3D vector is multipled.

**Return**

Returns the self `Vec3` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec3(1.0, 2.0, 3.0);
let v2 = new Camel.Vec3(1.0, 1.0, 1.0);
v1.Multiply(v2);

// Print the vector
console.log(v1.LoadVecFloat());
```
***
#### `Divide`
Divides the 3D vector.

**Parameter**
* `vector:object` - The 3D vector is divided. Required

**Return**

Returns the self `Vec3` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec3(1.0, 2.0, 3.0);
let v2 = new Camel.Vec3(1.0, 1.0, 1.0);
v1.Divide(v2);

// Print the vector
console.log(v1.LoadVecFloaf());
```
***
#### `Scale`
Scales the 3D vector.

**Parameter**
* `value:number` - The scaled value. Required

**Return**

Returns the self `Vec3` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec3(1.0, 2.0, 3.0);
v1.Scale(2.0);

// Print the vector
console.log(v1.LoadVecFloat());
```
***
#### `SqrtLen`
Retrieves square root of the length.

**Parameter**
* Has no parameter.

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec3(10.0, 2.0, 3.0);
let n = v.SqrtLen();

// Print the result
console.log(n);
```
***
#### `Length`
Computes and returns the length of the vector.

**Parameter**
* Has no parameter.

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec3(1.0, 2.0, 3.0);
let l = v.Length();

// Print the length
console.log(l);
```
***
#### `SqrtDist`
Retrieves square root of the distance.

**Parameter**
* `target:object` - The 3D vector instance object. Required

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec3(1.0, 1.0, 3.0);
let v2 = new Camel.Vec3(1.0, 1.0, 1.0);
let n = v1.SqrtDist(v2);

// Print the result
console.log(n);
```
***
#### `Distance`
Retrieves the distance with an another vector.

**Parameter**
* `vector:object` - The 3D vector instance object. Required

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec3(1.0, 2.0, 3.0);
let v2 = new Camel.Vec3(1.0, 2.0, 3.0);
let d = v1.Distance(v2);

// Print the distance
console.log(d);
```
***
#### `Symmetry`
Symmetry the vector via a center point.

**Parameters**
* `x:number` - The position x-coordinate of center point. Required
* `y:number` - The position y-coordinate of center point. Required
* `z:number` - The position z-coordinate of center point. Required

**Return**

Returns the self `Vec3` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec3(1.0, 2.0, 3.0);
v.Symmetry(1.0, 1.0, 1.0);

// Print the vector
console.log(v.LoadVecFloat());
```
***
#### `Inverse`
Computes and returns the inversed vector.

**Parameter**
* Has no paramter.

**Return**

Returns the self `Vec3` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec3(1.0, 2.0, 3.0);
v.Inverse();

// Print the vector
console.log(v.LoadVecFloat());
```
***
#### `Normalize`
Computes and returns the normalized 3D vector.

**Parameter**
* `vector:object` - If it's provided, receives the normalized vector from this vector.

**Return**

Returns the new `Vec3` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec3(1.0, 2.0, 3.0);
let n = v.Normalize();

// Print the normalize
console.log(n);
```
***
#### `Dot`
Computes and returns the 3D vector dot between the self vector and an another vector.

**Parameter**
* `vector:object` - The vector has been dotted. Required

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec3(1.0, 2.0, 3.0);
let v2 = new Camel.Vec3(1.0, 2.5, 3.5);
let dot = v1.Dot(v2);

// Print the dot
console.log(dot);
```
***
#### `Cross`
Computes and returns the 3D vector cross between the self vector and an another vector.

**Parameter**
* `vector:object` - The vector has been crossed. Required

**Return**

Returns the new `Vec3` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec3(1.0, 2.0, 3.0);
let v2 = new Camel.Vec3(1.0, 2.5, 3.5);
let cross = v1.Cross(v2);

// Print the cross
console.log(cross);
```
***
#### `Lerp`
Computes and returns the slurp interpolation between the self vector and an another vector.

**Parameter**
* `vector:object` - The vector has been lerp. Required
* `deltatime:number` - The time in miliseconds.

**Return**

Return the new `Vec3` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec3(1.0, 2.0, 3.0);
let v2 = new Camel.Vec3(1.2, 2.5, 3.5);
let lerp = v1.Lerp(v2, dt);

// Print the lerp
console.log(lerp);
```
***
#### `Hermite`
Performs a linear interpolation between two control point.

**Parameters**
* `a:object` - The first operand. Required
* `b:object` - The second operand. Required
* `c:object` - The third operand. Required
* `d:object` - The fourth operand. Required
* `deltatime:number` - The interpolation time. Required
* `out:object` - The output of hermite. If it has been set, if true value returns the new result, otherwise it changes value of current object or changes value of out object.

**Return**

Returns the new `Vec3` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec3(1.0, 2.0, 3.0);
let v2 = new Camel.Vec3(1.3, 2.5, 1.5);
let v3 = new Camel.Vec3(1.7, 2.2, 4.5);
let v4 = new Camel.Vec3(3.0, 2.2, 1.5);
let v5 = new Camel.Vec3(1.2, 2.5, 3.5);
let hermite = v1.Hermite(v2, v3, v4, v5, dt);

// Print Hermite
console.log(hermite);
```
***
#### `Bezier`
Performs a bezier interpolation between two control point.

**Parameters**
* `a:object` - The first operand. Required
* `b:object` - The second operand. Required
* `c:object` - The third operand. Required
* `d:object` - The fourth operand.
* `deltatime:number` - The interpolation time. Required
* `out:object` - The output of bezier. If it has been set, if true value returns the new result, otherwise it changes value of current object or changes value of out object.

**Return**

Returns the new `Vec3` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec3(1.0, 2.0, 3.0);
let v2 = new Camel.Vec3(1.3, 2.5, 1.5);
let v3 = new Camel.Vec3(1.7, 2.2, 4.5);
let v4 = new Camel.Vec3(3.0, 2.2, 1.5);
let v5 = new Camel.Vec3(1.2, 2.5, 3.5);
let bezier = v1.Bezier(v2, v3, v4, v5, dt);

// Print Hermite
console.log(hermite);
```
***
#### `Random`
Makes random 3D vector with the given scale.

**Parameter**
* `scale:number` - The length of result vector. Required

**Return**

Returns the self `Vec3` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec3(1.0, 2.0, 3.0);
v.Random(10.0);

// Print the vector
console.log(v.LoadVecFloat());
```
***
#### `TransformMat3`
Transforms with a 3x3 matrix.

**Parameter**
* `mx33:object` - The 3x3 matrix for transforming. Required

**Return**

Returns the self `Vec3` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec3(1.0, 2.0, 3.0);
v.TransformMat3(mat); // mat instanced by Camel.Mx33

// Print the vector
console.log(v.LoadVecFloat());
```
***
#### `TransformMat4`
Transforms with a 4x4 matrix.

**Parameter**
* `mx44:object` - The 4x4 matrix for transforming. Required

**Return**

Returns the self `Vec3` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec3(1.0, 2.0, 3.0);
v.TransformMat4(mat); // mat instanced by Camel.Mx44

// Print the vector
console.log(v.LoadVecFloat());
```
***
#### `TransformQuat`
Transforms with a quaternion.

**Parameter**
* `quat:object` - The quaternion for transforming. Required

**Return**

Returns the self `Vec3` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec3(1.0, 2.0, 3.0);
v.TransformQuat(quat); // quat instanced by Camel.Quat

// Print the vector
console.log(v.LoadVecFloat());
```
***
#### `Angle`
Computes and returns the angle between self 3D vector and an another 3D vector.

**Parameter**
* `vector:object` - The 3D vector for computing. Required

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec3(1.0, 2.0, 3.0);
let v2 = new Camel.Vec3(4.0, 4.5, 5.5);
let angle = v1.Angle(v2);

// Print the angle
console.log(angle);
```
***
#### `ToString`
Retrieves the class name string.

**Parameter**
* Has no parameter.

**Return**

Returns the string.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec3(1.0, 2.0, 3.0);

// Print the class name
console.log(v.ToString());
```
***
#### `InstanceOf`
Retrieves the class name string.

**Parameter**
* Has no parameter.

**Return**

Returns the string.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec3(1.0, 2.0, 3.0);

// Print the class name
console.log(v.InstanceOf());
```