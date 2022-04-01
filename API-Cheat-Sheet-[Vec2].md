> *Contains the members and methods calculate vector2D.*

**Parameters**
* `x:number` - The position x-coordinate of vector. Required
* `y:number` - The position y-coordinate of vector. Required

**Return**

Returns the new `Vec2` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec2(10, 20);

// Print the vector
console.log(v.vec);
```
***
### Properties
#### `vec`
Holds the `Float32Array(2)`.

**Value**

The `Float32Array` data.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = Camel.Vec2(10.0, 10.0);

// Print the vec
console.log(v.vec);
```
***
### Methods
#### `LoadVecFloat`
Retrieves the vector coordinate data.

**Parameter**
* Has no parameter.

**Return**

Returns the `Float32Array` data.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec2(1.0, 1.0);
let data = v.LoadVecFloat();

// Print the vector
console.log(data);
```
***
#### `SetVector`
Sets the 2D vector.

**Parameter**
* `x:number` - The x-coordinate of the vector. Required
* `y:number` - The y-coordinate of the vector. Required

**Return**

Returns the self `Vec2` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = Camel.Vec2(1.0, 1.0);

// Set the vector
v.SetVector(2.0, 2.0);

// Print the vector
console.log(v.LoadVecFloat());
```
***
#### `Clone`
Duplicates the 2D vector.

**Parameter**
* `target:any` - The 2D vector is cloned. Required

**Return**

Returns the self `Vec2` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec2(1.0, 1.0);

// Clone the vector
let v1 = null;
v.Clone(v1);

// Print the vectors
console.log(v, v1);
```
***
#### `Add`
Adds the vector.

**Parameter**
* `offset:object` - The vector object is added. Required

**Return**

Returns the self `Vec2` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec2(1.0, 1.0);
let v2 = new Camel.Vec2(1.0, 1.0);

// Add the vector
v1.Add(v2);

// Print the vector
console.log(v1.LoadVecFloat());
```
***
#### `Subtract`
Subtracts the vector.

**Parameter**
* `offset:object` - The vector is substracted. Required

**Return**

Returns the self `Vec2` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec2(1.0, 1.0);
let v2 = new Camel.Vec2(1.0, 1.0);

// Subtract the vector
v1.Subtract(v2);

// Print the vector
console.log(v1.LoadVecFloat());
```
***
#### `Multiply`
Multiply the vector.

**Parameter**
* `offset:object` - The vector is multiplied. Required

**Return**

Returns the self `Vec2` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec2(1.0, 1.0);
let v2 = new Camel.Vec2(2.0, 2.0);

// Multiply the vector
v1.Multiply(v2);

// Print the vector
console.log(v1.LoadVecFloat());
```
***
#### `Divide`
Divides the vector.

**Parameter**
* `offset:object` - The vector is divided. Required

**Return**

Returns the self `Vec2` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec2(1.0, 1.0);
let v2 = new Camel.Vec2(2.0, 2.0);

// Divide the vector
v1.Divide(v2);

// Print the vector
console.log(v1);
```
***
#### `Scale`
Scales the 2D vector.

**Parameter**
* `value:number` - The number is scaled by. Required

**Return**

Returns the self `Vec2` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec2(1.0, 1.0);

// Scale the vector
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

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec2(4.0, 4.0);

// Print square root of the vector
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

let v = new Camel.Vec2();

// Print the length
console.log(v.Length());
```
***
#### `SqrtDist`
Retrieves the square root of the distance.

**Parameter**
* `target:number` - The end vector. Required

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec2(0.0, 0.0);
let v2 = new Camel.Vec2(5.0, 5.0);

// Print the square
console.log(v1.SqrtDist(v2));
```
***
#### `Distance`
Retrieves the distance with an another vector.

**Parameter**
* Has no parameter.

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec2(1.0, 1.0);
let v2 = new Camel.Vec2(10.0, 10.0);

// Print the distance
console.log(v1.Distance(v2));
```
***
#### `Symmetry`
Symmetry the vector via a center point.

**Parameter**
* `x:number` - The x-coordinate of center point. Required
* `y:number` - The y-coordinate of center point. Required

**Return**

Returns the self `Vec2` instance with the changed coordinate.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec2(10.0, 10.0);
v1.Symmetry(0.0, 0.0);
```
***
#### `Inverse`
Retrieves the inversed vector.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Vec2` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec2(10.0, 10.0);
let i = v1.Inverse();

// Print the inverse
console.log(i);
```
***
#### `Normalize`
Computes and returns the normalized 2D vector.

**Parameter**
* `input:object` - If vector input is provided, returns the normalized vector from this vector. Optional

**Return**

Returns the self `Vec2` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec2(10.0, 10.0);
let n = v.Normalize();

// Print the normalize
console.log(n);
```
***
#### `Dot`
Computes and returns the 2D vector dot between the self vector and an another vector.

**Parameter**
* `target:object` - The vector is dotted. Required

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec2(10.0, 10.0);
let v2 = new Camel.Vec2(1.0, 1.0);
let dot = v1.Dot(v2);

// Print the dot
console.log(dot);
```
***
#### `Cross`
Computes and returns the 2D vector cross between the self vector and an another vector.

**Parameter**
* `target:object` - The vector is crossed. Required

**Return**

Returns the self `Vec2` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec2(10.0, 10.0);
let v2 = new Camel.Vec2(1.0, 1.0);
let result = v1.Cross(v2);

// Print the result
console.log(result);
```
***
#### `Lerp`
Computes and returns the slurp interpolation between the self vector and an another vector.

**Parameter**
* `target:number` - The vector is lerp. Required
* `time:number` - The time in miliseconds. Required

**Return**

Returns the self `Vec2` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v1 = new Camel.Vec2(10.0, 10.0);
let v2 = new Camel.Vec2(1.0, 1.0);
let lerp = v1.Lerp(v2, dt);

// Print the result
console.log(lerp);
```
***
#### `Random`
Makes random 2D vector with the given scale.

**Parameter**
* `scale:number` - The length of the result vector. Required

**Return**

Returns the self `Vec2` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec2(10.0, 10.0);
v.Random(3.0);

// Print the vector
console.log(v1.LoadVecFloat());
```
***
#### `TransformMat2`
Transforms with a 2x2 matrix.

**Parameter**
* `mx22:object` - The 2x2 matrix for transforming.

**Return**

Returns the self `Vec2` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec2(10.0, 10.0);
v.TransformMat2(mat2); // the mat2 object had instanced by Camel.Mx22

// Print the vector
console.log(v);
```
***
#### `TransformMat2d`
Transforms with a 2x3 matrix.

**Parameter**
* `mx23:object` - The 2x3 matrix for transforming.

**Return**

Returns the self `Vec2` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec2(10.0, 10.0);
v.TransformMat2d(m2d); // the m2d object had instanced by Camel.Mx23

// Print the vector
console.log(v);
```
***
#### `TransformMat3`
Transforms with a 3x3 matrix.

**Parameter**
* `mx33:object` - The 3x3 matrix for transforming.

**Return**

Returns the self `Vec2` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec2(10.0, 10.0);
v.TransformMat3(mat); // the mat object had instanced by Camel.Mx33

// Print the vector
console.log(v);
```
***
#### `TransformMat4`
Transforms with a 4x4 matrix.

**Parameter**
* `mx44:object` - The 4x4 matrix for transforming.

**Return**

Returns the self `Vec2` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec2(10.0, 10.0);
v.TransformMat4(mat); // the mat object had instanced by Camel.Mx33

// Print the vector
console.log(v);
```
***
#### `ToString`
Retrieves the class name string.

**Parameter**
* Has no parameter.

**Return**

Returns the string presents the class name.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec2(10.0, 10.0);

// Print the class name
console.log(v.ToString());
```
***
#### `InstanceOf`
Retrieves the class name string.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Vec2` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let v = new Camel.Vec2(10.0, 10.0);

// Print the class name
console.log(v.InstanceOf());
```