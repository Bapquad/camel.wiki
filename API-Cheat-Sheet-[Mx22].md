> *Contains the members and methods calculate 2x2 matrix.*

**Parameter**
* `x1:number` - The x1 component of matrix. Required
* `y1:number` - The y1 component of matrix. Required
* `x2:number` - The x2 component of matrix. Required
* `y2:number` - The y2 component of matrix. Required

**Return**

Returns the new `Mx22` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx22(1, 2, 1, 4);

// Print the matrix
console.log(mx.mat);
```
***
### Properties
#### `mat`
Holds the `Float32Array(4)` data.

**Value**

The Float32Array(4) data.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx22(1.0, 2.0, 3.0, 1.0);

// Print the matrix
console.log(mx.mat);
```
***
### Methods
#### `LoadMXFloat`
Retrieves the `Float32Array(4)` data.

**Parameter**
* Has no parameter.

**Return**

Returns the `Float32Array(4)` data.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx22(1.0, 2.0, 3.0, 1.0);

// Print the matrix
console.log(mx.LoadMXFloat());
```
***
#### `SetMatrix`
Sets matrix data.

**Parameters**
* `x1:number` - The x1-component of the matrix. Required
* `y1:number` - The y1-component of the matrix. Required
* `x2:number` - The x2-component of the matrix. Required
* `y2:number` - The y2-component of the matrix. Required

**Return**

Returns the self `Mx22` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx22(1.0, 2.0, 3.0, 1.0);
mx.SetMatrix(2.0, 3.0, 4.0, 1.0);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Clone`
Duplicates the `Mx22` instance.

**Parameter**
* Has no parameter.

**Return**

Returns the new `Mx22` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx1 = new Camel.Mx22(1.0, 2.0, 3.0, 0.0);
let mx2 = mx1.Clone();

// Print the cloned matrix
console.log(mx2);
```
***
#### `Identity`
Sets 2x2 matrix value to identity 2x2 matrix.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Mx22` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx22(1.0, 2.0, 3.0, 0.0);
mx.Identity();

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Transpose`
Transposes the value of 2x2 matrix object.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Mx22` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx22(1.0, 2.0, 3.0, 0.0);
mx.Transpose();

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Invert`
Inverts the value of 2x2 matrix object.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Mx22` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx22(1.0, 2.0, 3.0, 0.0);
mx.Invert();

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Adjoint`
Calculates the adjugate of a 2x2 matrix object.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Mx22` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx22(1.0, 2.0, 3.0, 0.0);
mx.Adjoint();

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Determinant`
Calculates the determinant of a 2x2 matrix object.

**Parameter**
* Has no parameter.

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx22(1.0, 2.0, 3.0, 0.0);

// Print the result
console.log(mx.Determinant());
```
***
#### `Multiply`
Multiples the 2x2 matrix with an another 2x2 matrix.

**Parameter**
* `mat:object` - The 2x2 matrix is multipled. Required

**Return**

Returns the self `Mx22` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx1 = new Camel.Mx22(1.0, 2.0, 3.0, 0.0);
let mx2 = new Camel.Mx22(0.0, 0.5, 2.5, 0.0);
mx1.Multiply(mx2);

// Print the matrix
console.log(mx1.LoadMxFloat());
```
***
#### `Rotate`
Rotates the 2x2 matrix by the given angle.

**Parameter**
* `angle:number` - The rotation angle. Required

**Return**

Returns the self `Mx22` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx22(1.0, 2.0, 3.0, 0.0);
mx.Rotate(45.0);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Scale`
Scales the 2x2 matrix by the dimension with the given vector.

**Parameter**
* `vector:object` - The 2D vector presents the dimension. Required

**Return**

Returns the self `Mx22` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx22(1.0, 2.0, 3.0, 0.0);
let v = new Camel.Vec2(1.0, 2.0);
mx.Scale(v);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `FromRotation`
Rotates the 2x2 matrix by the given angle.

This is equivalent to (but much faster than): `Camel.Mx22.prototype.Identity`, `Camel.Mx22.prototype.Rotate`.

**Parameter**
* `angle:number` - The rotation angle. Required

**Return**

Returns the self `Mx22` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx22(1.0, 2.0, 3.0, 0.0);
mx.FromRotation(45.0);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `FromScaling`
Scales the 2x2 matrix by the given 2D vector.

This is equivalent to (but much faster than): `Camel.Mx22.prototype.Identity`, `Camel.Mx22.prototype.Scale`.

**Parameter**
* `vector:object` - The 2D vector for scaling. Required

**Return**

Returns the self `Mx22` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx22(1.0, 2.0, 3.0, 0.0);
let v = new Camel.Vec2(1.0, 2.0);
mx.FromScaling(v);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Frob`
Retrieves the Frobenius norm of 2x2 matrix.

**Parameter**
* Has no parameter.

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx22(1.0, 2.0, 3.0, 0.0);

// Print the result
console.log(mx.Frob());
```
***
#### `LDU`
Scales the 2x2 matrix by the scaled 2D vector. 

This is equivalent to (but much faster than): `Camel.Mx22.prototype.Identity`, `Camel.Mx22.prototype.Scale`.

**Parameter**
* `L:object` - The L matrix component. Required
* `D:object` - The D matrix component. Required
* `U:object` - The U matrix component. Required

**Return**

Returns the array contains L, D, U components.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx22(1.0, 2.0, 3.0, 0.0);
let mL = new Camel.Mx22(1.0, 1.2, 1.4, 0.0);
let mD = new Camel.Mx22(1.0, 1.2, 1.4, 0.0);
let mU = new Camel.Mx22(1.0, 1.2, 1.4, 0.0);

// Print the result
console.log(mx.LDU(mL, mD, mU));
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

let mx = new Camel.Mx22(1.0, 2.0, 3.0, 0.0);

// Print the class name
console.log(mx.ToString());
```
Using as static method.
```javascript
import {Camel} from '@bapquad/camel'

// Print the class name
console.log(Camel.Mx22.ToString());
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

let mx = new Camel.Mx22(1.0, 2.0, 3.0, 0.0);

// Print the class name
console.log(mx.InstanceOf());
```