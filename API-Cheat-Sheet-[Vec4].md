> *Contains the members and methods calculate vector4D.*

**Parameters**
* `x:number` - The vector x-coordinate. Required
* `y:number` - The vector y-coordinate. Required
* `z:number` - The vector z-coordinate. Required
* `w:number` - The status of vector. Required

**Return**

Returns the new `Vec4` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec4(10, 20, 30, 1);

// Print the vector
console.log(v.vec);
```
***
### Properties
#### `vec`
Hold the `Float32Array(4)`.

**Value**

The `Float32Array(4)` data.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec4(1.0, 2.0, 3.0, 1.0);

// Print the vector
console.log(v.vec);
```
***
### Methods
#### `LoadVecFloat`
Retrieves the `Float32Array(4)` data.

**Parameter**
* Has no parameter.

**Return**

Returns the `Float32Array(4)` data.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec4(1.0, 2.0, 3.0, 1.0);

// Print the vector
console.log(v.LoadVecFloat());
```
***
#### `SetVector`
Sets the 4D vector.

**Parameters**
* `x:number` - The vector x-ccordinate. Required
* `y:number` - The vector y-coordinate. Required
* `z:number` - The vector z-coordinate. Required
* `w:number` - The status of vector. Required

**Return**

Returns the self `Vec4` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec4(1.0, 2.0, 3.0, 1.0);
v.SetVector(1.0, 2.0, 3.0, 1.0);

// Print the vector
console.log(v.LoadVecFloat());
```
***
#### `Clone`
Duplicates the 4D vector.

**Parameter**
* Has no parameter.

**Return**

Returns the new `Vec4` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec4(1.0, 2.0, 3.0, 1.0);
let c = v.Clone();

// Print the cloned vector
console.log(c.LoadVecFloat());
```
***
#### `Add`
Adds the 4D vector.

**Parameter**
* `vector:object` - The vector is added. Required

**Return**

Returns the self `Vec4` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec4(1.0, 2.0, 3.0, 1.0);
let v2 = new Camel.Vec4(1.0, 1.0, 1.0, 1.0);
v1.Add(v2);

// Print the vector
console.log(v1.LoadVecFloat());
```
***
#### `Subtract`
Subtracts the 4D vector.

**Parameter**
* `vector:object` - The vector is subtracted. Required

**Return**

Returns the self `Vec4` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec4(1.0, 2.0, 3.0, 1.0);
let v2 = new Camel.Vec4(1.0, 1.0, 1.0, 1.0);
v1.Subtract(v2);

// Print the vector
console.log(v1.LoadVecFloat());
```
***
#### `Multiply`
Multiplies the 4D vector.

**Parameter**
* `vector:object` - The vector is multiplied. Required

**Return**

Returns the self `Vec4` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec4(1.0, 2.0, 3.0, 1.0);
let v2 = new Camel.Vec4(1.0, 1.0, 1.0, 1.0);
v1.Multiply(v2);

// Print the vector
console.log(v1.LoadVecFloat());
```
***
#### `Divide`
Divides the 4D vector.

**Parameter**
* `vector:object` - The vector is divided. Required

**Return**

Returns the self `Vec4` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec4(1.0, 2.0, 3.0, 1.0);
let v2 = new Camel.Vec4(1.0, 1.0, 1.0, 1.0);
v1.Divide(v2);

// Print the vector
console.log(v1.LoadVecFloat());
```
***
#### `Scale`
Scales the 4D vector.

**Parameter**
* `value:number` - The number is scaled. Required

**Return**

Returns the self `Vec4` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec4(1.0, 2.0, 3.0, 1.0);
v.Scale(2.0);

// Print the vector
console.log(v.LoadVecFloat());
```
***
#### `SqrtLen`
Retrieves square root of the length.

**Parameter**
* Has no parameter.

**Return**

Return the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec4(1.0, 2.0, 3.0, 1.0);

// Print the vector
console.log(v.SqrtLen());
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

let v = new Camel.Vec4(1.0, 2.0, 3.0, 1.0);

// Print the length
console.log(v.Length());
```
***
#### `SqrtDist`
Retrieves square root of the distance.

**Parameter**
* `vector:object` - The vector is computed with distance. Required

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec4(1.0, 2.0, 3.0, 1.0);
let v2 = new Camel.Vec4(1.0, 1.0, 1.0, 1.0);

// Print the square root
console.log(v1.SqrtDist(v2));
```
***
#### `Distance`
Retrieves the distance with an another vector.

**Parameter**
* `vector:object` - The vector is computed with distance. Required

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec4(1.0, 2.0, 3.0, 1.0);
let v2 = new Camel.Vec4(1.0, 1.0, 1.0, 1.0);

// Print the distance
console.log(v1.Distance(v2));
```
***
#### `Symmetry`
Symmetry the vector via a center point.

**Parameter**
* `x:number` - The x-coordinate of the center point. Required
* `y:number` - The y-coordinate of the center point. Required
* `z:number` - The z-coordinate of the center point. Required
* `w:number` - The status of the center point. Required

**Return**

Returns the self `Vec4` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec4(1.0, 2.0, 3.0, 1.0);
v.Symmetry(0.0, 0.0, 0.0, 1.0);

// Print the vector
console.log(v);
```
***
#### `Inverse`
Computes and returns the inversed vector.

**Parameter**
* Has no parameter.

**Return**

Return the self `Vec4` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec4(1.0, 2.0, 3.0, 1.0);

// Print the vector
console.log(v.Inverse());
```
***
#### `Normalize`
Computes and returns the normalized 4D vector.

**Parameter**
* `vector:object` - If the vector is inputed, retrieves the normalized vector from this vector. Optional

**Return**

Returns the new `Vec4` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec4(1.0, 2.0, 3.0, 1.0);

// Print the normalize vector
console.log(v.Normalize());
```
***
#### `Dot`
Computes and returns the 4D vector dot between the self vector and an another vector.

**Parameter**
* `vector:object` - The vector is dotted. Required

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec4(1.0, 2.0, 3.0, 1.0);
let v2 = new Camel.Vec4(1.0, 1.0, 1.0, 1.0);

// Print the dot
console.log(v1.Dot(v2));
```
***
#### `Lerp`
Computes and returns the slurp interpolation between the self vector and an another vector.

**Parameter**
* `vector:object` - The vector is computed with lerp. Required
* `deltatime:number` - The time in miliseconds. Required

**Return**

Returns the new `Vec4` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec4(1.0, 2.0, 3.0, 1.0);
let v2 = new Camel.Vec4(1.0, 1.0, 1.0, 1.0);

// Print the lerp
console.log(v1.Lerp(v2, dt));
```
***
#### `Random`
Makes random 4D vector with the given scale.

**Parameter**
* `scale:number` - The length of result vector. Required

**Return**

Returns the self `Vec4` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec4(1.0, 2.0, 3.0, 4.0);

// Print the vector
console.log(v.LoadVecFloat());
```
***
#### `TransformMat4`
Transforms with 4x4 matrix.

**Parameter**
* `mx44:object` - The 4x4 matrix for transforming. Required

**Return**

Returns the self `Vec4` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec4(1.0, 2.0, 3.0, 1.0);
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

Returns the self `Vec4` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec4(1.0, 2.0, 3.0, 1.0);
v.TransformQuat(quat); // quat instanced by Camel.Quat

// Print the vector
console.log(v.LoadVecFloat());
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

let v = new Camel.Vec4(1.0, 2.0, 3.0, 1.0);

// Print the class name
console.log(v.ToString());
```

Using with static method.
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec4(1.0, 2.0, 3.0, 1.0);

// Print the class name
console.log(Camel.Vec4.ToString());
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

let v = new Camel.Vec4(1.0, 2.0, 3.0, 1.0);

// Print the class name
console.log(v.InstanceOf());
```