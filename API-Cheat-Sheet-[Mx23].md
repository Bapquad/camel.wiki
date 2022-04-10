> *Contains the members and methods calculate 2x3 matrix.*

**Parameters**
* `x1:number` - The x1 component of the matrix. Required
* `y1:number` - The y1 component of the matrix. Required
* `z1:number` - The z1 component of the matrix. Required
* `x2:number` - The x2 component of the matrix. Required
* `y2:number` - The y2 component of the matrix. Required
* `z2:number` - The z2 component of the matrix. Required

**Return**

Returns new `Mx23` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx23(1, 2, 3, 3, 2, 1);

// Print the matrix
console.log(mx.mat);
```
***
### Properties
#### `mat`
Holds the `Float32Array(6)` data.

**Value**

The `Float32Array(6)` data.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx23(1.0, 2.0, 3.0, 1.0, 2.5, 1.0);

// Print the matrix
console.log(mx.mat);
```
***
### Methods
#### `LoadMXFloat`
Retrieves the `Float32Array(6)` data.

**Parameter**
* Has no parameter.

**Return**

Returns the `Float32Array(6)` data.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx23(1.0, 2.0, 3.0, 1.0, 2.5, 1.0);

// Print the matrix
console.log(mx.LoadMXFloat());
```
***
#### `SetMatrix`
Sets value for the 2x3 matrix.

**Parameters**
* `x1:number` - The x1 component of 2x3 matrix. Required
* `y1:number` - The y1 component of 2x3 matrix. Required
* `z1:number` - The z1 component of 2x3 matrix. Required
* `x2:number` - The x2 component of 2x3 matrix. Required
* `y2:number` - The y2 component of 2x3 matrix. Required
* `z2:number` - The z2 component of 2x3 matrix. Required

**Return**

Returns the self `Mx23` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx23(1.0, 2.0, 3.0, 1.0, 1.5, 1.0);
mx.SetMatrix(1.5, 2.5, 6.5, 2.5, 1.0, 1.5);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Clone`
Duplicates a 2x3 matrix.

**Parameter**
* Has no parameter.

**Return**

Returns the new `Mx23` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx23(1.0, 2.0, 3.0, 1.0, 1.5, 1.0);
let cm = mx.Clone();

// Print the cloned matrix
console.log(cm.LoadMxFloat());
```
***
#### `Identity`
Sets 2x3 matrix value to identity 2x3 matrix.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Mx23` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx23(1.0, 2.0, 1.5, 1.0, 1.5, 1.0);
mx.Identity();

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Invert`
Invert the value of 2x3 matrix object.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Mx23` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx23(1.0, 2.0, 1.5, 1.0, 1.5, 1.0);
mx.Invert();

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Determinant`
Calculates the determinant of a 2x3 matrix object.

**Parameter**
* Has no parameter.

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx23(1.0, 2.0, 1.5, 1.0, 1.5, 1.0);

// Print the result
console.log(mx.Determinant());
```
***
#### `Multiply`
Multiplies a 2x3 matrix.

**Parameter**
* `mat:object` - The matrix is multipled by. Required

**Return**

Returns the self `Mx23` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let m1 = new Camel.Mx23(1.0, 2.0, 1.5, 1.0, 1.5, 1.0);
let m2 = new Camel.Mx23(1.3, 1.0, 1.7, 1.0, 2.0, 1.0);
m1.Multiply(m2);

// Print the matrix
console.log(m1.LoadMxFloat());
```
***
#### `Rotate`
Rotates a 2x3 matrix.

**Parameter**
* `angle:number` - The rotation angle. Required

**Return**

Returns the self Mx23 instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx23(1.0, 2.0, 1.5, 1.0, 1.5, 1.0);
mx.Rotate(45.0);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Scale`
Scales the 2x3 matrix by the dimension with the given vector.

**Parameter**
* `vector:object` - The 2D vector presents the dimension. Required

**Return**

Returns the self `Mx23` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx23(1.0, 2.0, 1.5, 1.0, 1.5, 1.0);
let v = new Camel.Vec2(1.0, 2.0);
mx.Scale(v);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Translate`
Translates the 2x3 matrix by the dimension with the given vector.

**Parameter**
* `vector:object` - The 2D vector presents the dimension. Required

**Return**

Returns the self `Mx23` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx23(1.0, 2.0, 1.5, 1.0, 1.5, 1.0);
let v = new Camel.Vec2(1.0, 2.0);
mx.Translate(v);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `FromRotation`
Rotates the 2x3 matrix by the given angle.

This is equivalent to (but much faster than): `Camel.Mx23.prototype.Identity`, `Camel.Mx23.prototype.Rotate`.

**Parameter**
* `angle:number` - The rotation angle. Required

**Return**

Returns the self `Mx23` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx23(1.0, 2.0, 1.5, 1.0, 1.5, 1.0);
mx.FromRotation(45.0);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `FromScaling`
Scales the 2x3 matrix by the given 2D vector.

This is equivalent to (but much faster than): `Camel.Mx23.prototype.Identity`, `Camel.Mx23.prototype.Scale`.

**Parameter**
* `vector:object` - The 2D vector for scaling.Required

**Return**

Returns the self `Mx23` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx23(1.0, 2.0, 1.5, 1.0, 1.5, 1.0);
let v = new Camel.Vec2(1.0, 2.0);
mx.FromScaling(v);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `FromTranslation`
Translates the 2x3 matrix by the given 2D vector.

This is equivalent to (but much faster than): `Camel.Mx23.prototype.Identity`, `Camel.Mx23.prototype.Translate`.

**Parameter**
* `vector:object` - The 2D vector for translating. Required

**Return**

Returns the self `Mx23` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx23(1.0, 2.0, 1.5, 1.0, 1.5, 1.0);
let v = new Camel.Vec2(1.0, 2.0);
mx.FromTranslation(v);

// Print the matrix
console.log(mx.LoadMxFloat());
```
***
#### `Frob`
Retrieves the Frobenius norm of 2x3 matrix.

**Parameter**
* Has no parameter.

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx23(1.0, 2.0, 1.5, 1.0, 1.5, 1.0);

// Print the result
console.log(mx.Frob());
```
***
#### `ToString`
Receives the class name.

**Parameter**
* Has no parameter.

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx23(1.0, 2.0, 1.5, 1.0, 1.5, 1.0);

// Print the class name
console.log(mx.ToString());
```
Using as static method.
```javascript
import {Camel} from '@bapquad/camel'

// Print the class name
console.log(Camel.Mx23.ToString());
```
***
#### `InstanceOf`
Receives the class name.

**Parameter**
* Has no parameter.

**Return**

Returns the string.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let mx = new Camel.Mx23(1.0, 2.0, 1.5, 1.0, 1.5, 1.0);

// Print the class name
console.log(mx.InstanceOf());
```