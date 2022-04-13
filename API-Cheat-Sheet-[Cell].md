> *Manipulates the cell object.*

**Note:** This class extends from [`Particle`](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BParticle%5D).

**Parameter**
* `size:number` - The size of the cell. Required

**Return**

Returns new `Cell` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let cell = new Camel.Cell(10);

// Print the cell
console.log(cell);
```
***
### Methods
#### `ToString`
Retrieves the class name.

**Parameter**
* Has no parameter.

**Return**

Returns the string.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let cell = new Camel.Cell(10.0);

// Print the class name
console.log(cell.ToString());
```
Using as static method.
```javascript
import {Camel} from '@bapquad/camel'

// Print the class name
console.log(Camel.Cell.ToString());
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

let cell = new Camel.Cell(10.0);

// Print the class name
console.log(cell.InstanceOf());
```