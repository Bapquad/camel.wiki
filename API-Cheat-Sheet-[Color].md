> *Contains the members and methods manipulate the color and material.*

**Parameter**
* Has no parameter.

**Return**

Returns new `Color` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let color = new Camel.Color();

// Print the color
console.log(color);
```
***
### Properties
#### `cull`
Holds the boolean value which specifies assigned particle has 2-side material.

**Value**

The boolean value. Default, it is given by `true` value.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let color = new Camel.Color();
color.cull = false;

// Print the cull
console.log(color.cull);
```
***
#### `alpha`
Holds the alpha of material.

**Value**

The number. Default, it is given by `100` value.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let color = new Camel.Color();
color.SetAlpha(100);

// Print the alpha
console.log(color.alpha);
```
***
#### `shininess`
Holds the shininess of material.

**Return**

The number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let color = new Camel.Color();
color.SetShininess(5.0);

// Print the shininess
console.log(color.shininess);
```
***
### Methods
#### `SetDiffuse`
Sets the diffuse color.

**Parameters**
* `r:number` - The red channel. Limits from 0.0 to 255.0. Required
* `g:number` - The green channel. Limits from 0.0 to 255.0. Required
* `b:number` - The blue channel. Limits from 0.0 to 255.0. Required

**Return**

Returns the self `Color` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let color = new Camel.Color();
color.SetDiffuse(128.0, 128.0, 128.0);
```
***
#### `SetAmbient`
Sets the ambient color.

**Parameters**
* `r:number` - The red channel. Limits from 0.0 to 255.0. Required
* `g:number` - The green channel. Limits from 0.0 to 255.0. Required
* `b:number` - The blue channel. Limits from 0.0 to 255.0. Required

**Return**

Returns the self `Color` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let color = new Camel.Color();
color.SetAmbient(128.0, 128.0, 128.0);
```
***
#### `SetSpecular`
Sets the specular color.

**Parameters**
* `r:number` - The red channel. Limits from 0.0 to 255.0. Required
* `g:number` - The green channel. Limits from 0.0 to 255.0. Required
* `b:number` - The blue channel. Limits from 0.0 to 255.0. Required

**Return**

Returns the self `Color` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let color = new Camel.Color();
color.SetSpecular(128.0, 128.0, 128.0);
```
***
#### `Set2Side`
Sets the 2-side for material.

**Parameter**
* `value:boolean` - The 2-side material flag. Required

**Return**

Returns the self `Color` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let color = new Camel.Color();
color.Set2Side(true);
```
***
#### `SetShininess`
Sets the shininess of material.

**Parameter**
* `value:number` - The shininess of material. Required

**Return**

Returns the self `Color` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let color = new Camel.Color();
color.SetShininess(0.5);
```
***
#### `SetAlpha`
Sets the alpha of material.

**Parameter**
* `value:number` - The alpha of material. Required

**Return**

Returns the self `Color` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let color = new Camel.Color();
color.SetAlpha(50);
```
***
#### `GetAlpha`
Retrieves the alpha of material.

**Parameter**
* Has no parameter.

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let color = new Camel.Color();
color.SetAlpha(50);

// Print the alpha
console.log(color.GetAlpha());
```