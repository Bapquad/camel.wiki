> *Contains the members and methods manipulate 4x4 matrix used to transform.*

**Parameter**
* Has no parameter.

**Return**

Returns new `Transform` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let transform = new Camel.Transform();

// Print transform
console.log(transform);
```
***
### Properties
#### `mx`
Holds the `Float32Array(16)` value.

**Value**

The `Float32Array(16)` data.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let t = new Camel.Transform();

// Print the transform
console.log(t.mx);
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

let t = new Camel.Transform();

// Print the transform
console.log(t.LoadMXFloat());
```
***
#### `Identity`
Resets the `Float32Array(16)` value.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Transform` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let t = new Camel.Transform();
t.Identity(); 

// Print the transform
console.log(t.LoadMxFloat());
```
***
#### `GetPositionX`
Retrieves the x-coordinate position value.

**Parameter**
* Has no parameter.

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let t = new Camel.Transform();
let posX = t.GetPositionX();

// Print the position
console.log(posX);
```
***
#### `GetPositionY`
Retrieves the y-coordinate position value.

**Parameter**
* Has no parameter.

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let t = new Camel.Transform();
let posY = t.GetPositionY(); 

// Print the position
console.log(posY);
```
***
#### `GetPositionZ`
Retrieves the z-coordinate position value.

**Parameter**
* Has no parameter.

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let t = new Camel.Transform();
let posZ = t.GetPositionZ();

// Print the position
console.log(posZ);
```
***
#### `Translate`
Translates the matrix.

**Parameters**
* `x:number` - The x-coordinate for translating. Required
* `y:number` - The y-coordinate for translating. Required
* `z:number` - The z-coordinate for translating. Required

**Return**

Returns the self `Transform` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let t = new Camel.Transform();
t.Translate(1.0, 1.0, 1.0);

// Print the matrix
console.log(t.LoadMxFloat());
```
***
#### `TranslateX`
Translates the matrix with x axis only.

**Parameter**
* `value:number` - The x-coordinate for translating. Required

**Return**

Returns the self `Transform` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let t = new Camel.Transform();
t.TranslateX(1.0);

// Print the matrix
console.log(t.LoadMxFloat());
```
***
#### `TranslateY`
Translates the matrix with y axis only.

**Parameter**
* `value:number` - The y-coordinate for translating. Required

**Return**

Returns the self `Transform` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let t = new Camel.Transform();
t.TranslateY(1.0);

// Print the matrix
console.log(t.LoadMxFloat());
```
***
#### `TranslateZ`
Translates the matrix with z axis only.

**Parameter**
* `value:number` - The z-coordinate for translating. Required

**Return**

Returns the self `Transform` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let t = new Camel.Transform();
t.TranslateZ(1.0);

// Print the matrix
console.log(t.LoadMxFloat());
```
***
#### `Scale`
Scales the matrix.

**Parameters**
* `x:number` - The x-coordinate for scaling. Required
* `y:number` - The y-coordinate for scaling. Required
* `x:number` - The z-coordinate for scaling. Required

**Return**

Returns the self `Transform` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let t = new Camel.Transform();
t.Scale(1.0, 2.0, 1.0);

// Print the matrix
console.log(t.LoadMxFloat());
```
***
#### `ScaleX`
Scales the matrix with x axis only.

**Parameter**
* `value:number` - The x-coordinate for scaling. Required

**Return**

Returns the self `Transform` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let t = new Camel.Transform();
t.ScaleX(1.0);

// Print the matrix
console.log(t.LoadMxFloat());
```
***
#### `ScaleY`
Scales the matrix with y axis only.

**Parameter**
* `value:number` - The y-coordinate for scaling. Required

**Return**

Returns the self `Transform` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let t = new Camel.Transform();
t.ScaleY(1.0);

// Print the matrix
console.log(t.LoadMxFloat());
```
***
#### `ScaleZ`
Scales the matrix with z axis only.

**Parameter**
* `value:number` - The z-coordinate for scaling. Required

**Return**

Returns the self `Transform` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let t = new Camel.Transform();
t.ScaleZ(1.0);

// Print the matrix
console.log(t.LoadMxFloat());
```
***
#### `RotateX`
Rotates the matrix with x axis only.

**Parameter**
* `angle:number` - The angle for rotation. Required

**Return**

Returns the self `Transform` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let t = new Camel.Transform();
t.RotateX(45.0);

// Print the matrix
console.log(t.LoadMxFloat());
```
***
#### `RotateY`
Rotates the matrix with y axis only.

**Parameter**
* `angle:number` - The angle for rotation. Required

**Return**

Returns the self `Transform` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let t = new Camel.Transform();
t.RotateY(45.0);

// Print the matrix
console.log(t.LoadMxFloat());
```
***
#### `RotateZ`
Rotates the matrix with z axis only.

**Parameter**
* `angle:number` - The angle for rotation. Required

**Return**

Returns the self `Transform` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let t = new Camel.Transform();
t.RotateZ(45.0);

// Print the matrix
console.log(t.LoadMxFloat());
```