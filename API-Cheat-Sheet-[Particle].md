> *Manipulating the particle object.*

**Note:** This class extends from 
[Transform](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BTransform%5D), 
[Geometry](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BGeometry%5D),
[Material](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BMaterial%5D).

**Parameter**
* Has no parameter.

**Return**

Returns new `Particle` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let paticle = new Camel.Particle();

// Print the particle
console.log(particle);
```
***
### Properties
#### `visible`
Holds the boolean value which specifies the particle whether is visible or not.

**Value**

The boolean value. Default, it is given by `true` value.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let p = new Camel.Particle();
console.log(p.visible);
```
***
#### `disable`
Holds the boolean value which specifies the particle whether is enable or is disable.

**Value**

The boolean value. Default, it is given by `false` value.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let p = new Camel.Particle();
console.log(p.disable);
```
***
#### `freezed`
Holds the boolean value which specifies the particle whether has freezed or has not freezed.

**Value**

The boolean value. Default, it is given by `false` value.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let p = new Camel.Particle();
console.log(p.freezed);
```
***
### Methods
#### `Hide`
Hides the particle.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Particle` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let p = new Camel.Particle();
p.Hide();
```
***
#### `Show`
Shows the particle.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Particle` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let p = new Camel.Particle();
p.Show();
```
***
#### `Live`
Enable the particle.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Particle` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let p = new Camel.Particle();
p.Live();
```
***
#### `Dead`
Disable the particle.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Particle` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let p = new Camel.Particle();
p.Dead();
```
***
#### `Lock`
Locks the particle.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Particle` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let p = new Camel.Particle();
p.Lock();
```
***
#### `Free`
Unlock the particle.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Particle` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let p = new Camel.Particle();
p.Free();
```
***
#### `onTick`
Add a tick event into the particle.

**Parameter**
* `callback:function` - The function execute when event fired.

**Return**

Returns the void value.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let p = new Camel.Particle();
p.onTick((dt, particle) => 
{
  /** Do something */
  // ...
});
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

let p = new Camel.Particle();

// Print the class name
console.log(p.ToString());
```
Using as static method.
```javascript
import {Camel} from '@bapquad/camel'

// Print the class name
console.log(Camel.Particle.ToString());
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

let p = new Camel.Particle();

// Print the class name
console.log(p.InstanceOf());
```