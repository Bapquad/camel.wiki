> *Contains the members and methods manipulate the geometry.*

**Parameter**
* Has no parameter.

**Return**

Returns new `Geometry` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let geo = new Camel.Geometry();

// Print the geometry
console.log(geo);
```
***
### Properties
#### `vertexBuffer`
Holds the buffer which contains the vertices.

**Value**

The buffer of vertices.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let geo = new Camel.Geometry();
geo.CreateCell(10.0);

// Print the geometry
console.log(geo.vertexBuffer);
```
***
#### `indiceBuffer`
Holds the buffer which contains the indices.

**Value**

The buffer of indices.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let geo = new Camel.Geometry();
geo.CreateCell(10.0);

// Print the indice
console.log(geo.indiceBuffer);
```
***
#### `numberOfIndices`
Holds the number of indices.

**Value**

The number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let geo = new Camel.Geometry();
geo.CreateCell(10.0);

// Print the indices
console.log(geo.numberOfIndices);
```
***
### Methods
#### `CreateCell`
Creates the cell for quad square rendering.

**Parameter**
* `size:number` - The size of quad square. Required

**Return**

Returns the self `Geometry` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let geo = new Camel.Geometry();
geo.CreateCell(10.0);

// Print the geometry
console.log(geo);
```
***
#### `SetModel`
Sets model from JSON file path to buffer.

**Parameter**
* `path:string` - The path of the modal file. Required

**Return**

Returns the self `Geometry` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let geo = new Camel.Geometry();
geo.SetModel("http://json.com/object-model.json");

// Print the geometry
console.log(geo);
```