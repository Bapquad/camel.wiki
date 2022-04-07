> *Contains the members and methods calculate quaternion.*

**Parameters**
* `i:number` - The i component of the quaternion.
* `j:number` - The j component of the quaternion.
* `k:number` - The k component of the quaternion.
* `q:number` - The q component of the quaternion.

**Return**

Returns new `Quat` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let quat = new Camel.Quat(10, 20, 30, 1);

// Print the quat
console.log(quat.vec);
```
***
### Properties
#### `vec`
Holds the `Float32Array(4)` value.

**Value**

The `Float32Array(4)` data.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let quat = new Camel.Quat();

// Print the quaternion
console.log(quat.vec);
```
***
#### `sqlerp`
Performs a spherical linear interpolation with two control points.

**Value**

A spherical linear interpolation with two control points.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let quat = new Camel.Quat(1.0, 2.0, 3.0, 1.0);

// Print the quat
console.log(quat.sqlerp);
```
***
### Methods
#### `LoadVecFloat`
Retrieves the `Float32Array(4)` data.

**Parameter**
* Has no parameter.

**Return**

Returns the Float32Array(4) data.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let quat = new Camel.Quat(1.0, 2.0, 3.0, 1.0);

// Print the quaternion
console.log(quat.LoadVecFloat());
```
***
#### `SetValues`
Sets the quaternion.

**Parameters**
* `i:number` - The i-component of the quaternion. Required
* `j:number` - The j-component of the quaternion. Required
* `k:number` - The k-component of the quaternion. Required
* `q:number` - The q-component of the quaternion. Required

**Return**

Returns the self `Quat` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let quat = new Camel.Quat(1.0, 2.0, 3.0, 1.0);
quat.SetValues(1.1, 2.1, 3.1, 1.0);

// Print the quat
console.log(quat.LoadVecFloat());
```
***
#### `FromValues`
Sets the quaternion.

**Note:** This methos is extended from `Camel.Vec4.SetVector`.

**Parameters**
* `i:number` - The i-component of the quaternion. Required
* `j:number` - The j-component of the quaternion. Required
* `k:number` - The k-component of the quaternion. Required
* `q:number` - The q-component of the quaternion. Required

**Return**

Returns the self `Quat` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let quat = new Camel.Quat(1.0, 2.0, 3.0, 1.0);
quat.FromValues(1.1, 2.1, 3.1, 1.0);

// Print the quaternion
console.log(quat.LoadVecFloat());
```
***
#### `Clone`
Duplicates the quaternion.

**Note:** This method is extended from `Camel.Vec4.Clone`.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Quat` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let q = new Camel.Quat(1.0, 2.0, 3.0, 1.0);
let c = quat.Clone();

// Print the quaternion
console.log(q.LoadVecFloat());
```
***
#### `Add`
Adds the quaternion.

**Note:** This method is extended from `Camel.Vec4.Add`.

**Parameter**
* `quat:object` - The quaternion is added. Required

**Return**

Returns the self `Quat` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let q1 = new Camel.Quat(1.0, 2.0, 3.0, 1.0);
let q2 = new Camel.Quat(1.0, 1.0, 1.0, 1.0);
q1.Add(q2);

// Print the quaternion
console.log(q1.LoadVecFloat());
```
***
#### `Subtract`
Subtracts the quaternion.

**Note:** This method is extended from `Camel.Vec4.Subtract`.

**Parameter**
* `quat:object` - The quaternion is subtracted. Required

**Return**

Returns the self `Quat` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let q1 = new Camel.Quat(1.0, 2.0, 3.0, 1.0);
let q2 = new Camel.Quat(1.0, 1.0, 1.0, 1.0);
q1.Subtract(q2);

// Print the quaternion
console.log(q1.LoadVecFloat());
```
***
#### `Multiply`
Multiples the quaternion.

**Note:** This method is extended from `Camel.Vec4.Multiply`.

**Parameter**
* `quat:object` - The quaternion is multiplied. Required

**Return**

Returns the self `Quat` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let q1 = new Camel.Quat(1.0, 2.0, 3.0, 1.0);
let q2 = new Camel.Quat(1.0, 1.0, 1.0, 1.0);
q1.Multiply(q2);

// Print the quaternion
console.log(q1.LoadVecFloat());
```
***
#### `Divide`
Divides the quaternion.

**Note:** This method is extended from `Camel.Vec4.Divide`.

**Parameter**
* `quat:object` - The quaternion is divided. Required

**Return**

Returns the self `Quat` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let q1 = new Camel.Quat(1.0, 2.0, 3.0, 1.0);
let q2 = new Camel.Quat(1.0, 1.0, 1.0, 1.0);
q1.Divide(q2);

// Print the quaternion
console.log(q1.LoadVecFloat());
```
***
#### `Scale`
Scales the quaternion.

**Note:** This method is extended from `Camel.Vec4.Scale`.

**Parameter**
* `value:number` - The number is used to scale. Required

**Return**

Returns the self `Quat` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let q = new Camel.Quat(1.0, 2.0, 3.0, 1.0);
q.Scale(2.0);

// Print the quaternion
console.log(q.LoadVecFloat());
```
***
#### `Dot`
Computes and returns the quaternion dot between the self vector and an another vector.

**Note:** This method is extended from `Camel.Vec4.Dot`.

**Parameter**
* `quat:object` - The quaternion is used to compute the dot. Required

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let q1 = new Camel.Quat(1.0, 2.0, 3.0, 1.0);
let q2 = new Camel.Quat(1.0, 1.0, 1.0, 1.0);

// Print the result
console.log(q1.Dot(q2));
```
***
#### `Lerp`
Computes and returns the slurp interpolation between the self vector and an another vector.

**Note:** This method is extended from `Camel.Vec4.Lerp`.

**Parameters**
* `quat:object` - The quaternion is computed with lerp. Required
* `deltatime:number` - The time in miliseconds. Required

**Return**

Returns the new `Quat` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let q1 = new Camel.Quat(1.0, 2.0, 3.0, 1.0);
let q2 = new Camel.Quat(1.0, 1.0, 1.0, 1.0);

// Print the lerp
console.log(q1.Lerp(q2, dt));
```
***
#### `SqrtLen`
Retrieves square root of the length.

**Parameters**
* Has no parameter.

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let q = new Camel.Quat(1.0, 2.0, 3.0, 1.0);

// Print the quaternion
console.log(q.SqrtLen());
```
***
#### `Length`
Computes and returns the length.

**Parameter**
* Has no parameter.

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let q = new Camel.Quat(1.0, 2.0, 3.0, 1.0);

// Print the length
console.log(q.Length());
```
***
#### `SqrtDist`
Retrieves square root of the distance.

**Parameter**
* `quat:object` - The quaternion is computed with distance. Required

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let q1 = new Camel.Quat(1.0, 2.0, 3.0, 1.0);
let q2 = new Camel.Quat(1.0, 1.0, 1.0, 1.0);

// Print the square root
console.log(q1.SqrtDist(q2));
```
***
#### `Distance`
Retrieves square root of the distance.

**Parameter**
* `quat:object` - The quaternion is computed with distance. Required

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let q1 = new Camel.Quat(1.0, 2.0, 3.0, 1.0);
let q2 = new Camel.Quat(1.0, 1.0, 1.0, 1.0);

// Print the distance
console.log(q1.Distance(q2));
```
***
#### `Normalize`
Computes and returns the normalized quaternion.

**Parameter**
* `vector:object` - If the vector is inputed, retrieves the normalized vector from this vector. Optional

**Return**

Returns the new `Quat` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let q = new Camel.Quat(1.0, 2.0, 3.0, 1.0);

// Print the normalize vector
console.log(q.Normalize());
```
***
#### `Identity`
Sets value so the current quaternion to the identity quaternion.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Quat` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let q = new Camel.Quat(1.0, 2.0, 3.0, 1.0);
q.Identity();

// Print the quaternion
console.log(q.LoadVecFloat());
```
***
#### `SetAxisAngle`
Sets the quaternion from angle and axis rotation.

**Parameters**
* `vec3:object` - The rotation axis. Required
* `angle:number` - The rotation angle. Required

**Return**

Returns the self `Quat` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let q = new Camel.Quat(1.0, 2.0, 3.0, 1.0);
q.SetAxisAngle(new Camel.Vec3(1.0, 2.0, 3.0), 45.0);

// Print the quaternion
console.log(q.LoadVecFloat());
```
***
#### `RotateX`
Sets x-rotation of the quaternion from an angle.

**Parameter**
* `angle:number` - The rotation angle. Required

**Return**

Returns the self `Quat` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let q = new Camel.Quat(1.0, 2.0, 3.0, 1.0);
q.RotateX(45.0);

// Prnt the quaternion
console.log(q.LoadVecFloat());
```
***
#### `RotateY`
Sets y-rotation of the quaternion from an angle.

**Parameter**
* `angle:number` - The rotation angle. Required

**Return**

Returns the self `Quat` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let q = new Camel.Quat(1.0, 2.0, 3.0, 1.0);
q.RotateY(45.0);

// Print the quaternion
console.log(q.LoadVecFloat());
```
***
#### `RotateZ`
Sets z-rotation of the quaternion from an angle.

**Parameter**
* `angle:number` - The rotation angle. Required

**Return**

Returns the self `Quat` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let q = new Camel.Quat(1.0, 2.0, 3.0, 1.0);
q.RotateZ(45.0);

// Print the quaternion
console.log(q.LoadVecFloat());
```
***
#### `CalculateW`
Calculates the w component of a quaternion from the x, y, and z components. Assumes that quaternion is 1 unit in length. Any existing w component will be ignored.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Quat` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let q = new Camel.Quat(1.0, 2.0, 3.0, 1.0);
q.CalculateW();

// Print the quaternion
console.log(q.LoadVecFloat());
```
***
#### `Invert`
Calculates the inverse of the quaternion.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Quat` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let q = new Camel.Quat(1.0, 2.0, 3.0, 1.0);
q.Invert();

// Print the quaternion
console.log(q.LoadVecFloat());
```
***
#### `Conjugate`
Calculates the conjugate of the quaternion If the quaternion is normalized, this function is faster than quaternion.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Quat` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let q = new Camel.Quat(1.0, 2.0, 3.0, 1.0);
q.Conjugate();

// Print the quaternion
console.log(q.LoadVecFloat());
```
***
#### `FromMat3`
Creates a quaternion from the given 3x3 rotation matrix.

**Parameter**
* `mx33:object` - The 3x3 matrix presents rotation matrix. Required

**Return**

Returns the self `Quat` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let q = new Camel.Quat(1.0, 2.0, 3.0, 1.0);
q.FromMat3(mat); // mat instanced by Camel.Mx33

// Print the quaternion
console.log(q.LoadVecFloat());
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

let q = new Camel.Quat(1.0, 2.0, 3.0, 4.0);

// Print the class name
console.log(q.ToString());
```
Using as the static method.
```javascript
import {Camel} from '@bapquad/camel'

// Print the class name
console.log(Camel.Quat.ToString());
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

let q = new Camel.Quat(1.0, 2.0, 3.0, 1.0);

// Print the class name
console.log(q.InstanceOf());
```