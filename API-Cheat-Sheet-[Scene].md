> *Contains the members and methods manipulate the scene.*

**Parameter**
* `start:function` - The function used to initialize the scene. Required
* `update:function` - The function used to update the scene. Required
* `render:function` - The function used to render the scene. Required
* `beforeRender:function` - The function called before rendering. Required

**Return**

Returns new `Scene` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let scene = new Camel.Scene((s) => {
  // Prepare the scene
});
```
***
#### `visible`
Holds the flag which specifies whether the scene is visible or not.

Default, it had set to `true` value.

**Value**

The boolean value.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let scene = new Camel.Scene();

// Print the scene
console.log(scene.visible);
```
***
#### `disable`
Holds the flag which specifies whether the scene is disable or is enable.

Default, it had set to `false` value.

**Value**

The boolean value.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let scene = new Camel.Scene();

// Print the scene
console.log(scene.disable);
```
***
#### `AddRenderer`
Adds a renderer to list of renderers.

**Parameter**
* `renderer:constant` - The renderer used to render the scene. Required

**Return**

Returns the self `Scene` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let scene = new Camel.Scene();

// Add a renderer
scene.AddRenderer(CAMEL_RENDERER_TEXTURE);
```
***
#### `Pass`
Render the scene.

**Parameter**
* `renderer:constant` - The renderer used to render the scene. Required

**Return**

Returns the void value.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let scene = new Camel.Scene();

// Render the scene
scene.Pass(CAMEL_RENDERER_TEXTURE);
```
***
#### `AddChild`
Adds a particle to the scene.

**Parameter**
* `particle:object` - The particle is rendered with the scene. Required

**Return**

Returns the object which had added.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let scene = new Camel.Scene();

...
// Add a particle
scene.AddChild(particle);
```
***
#### `AddLight`
Adds a light to the scene.

**Parameter**
* `light:object` - The light used to lighting the scene. Required

**Return**

Returns the light which has added.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let scene = new Camel.Scene();
...
// Adds a light
scene.AddLight(light);
```