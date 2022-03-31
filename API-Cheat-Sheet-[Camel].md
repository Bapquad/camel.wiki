> *Create new an engine instance. And manipulating the camel engine object.*

**Parameters**
* `canvasID:string` - The ID of canvas tag. Required
* `settings:object` - The settings of WebGL. Optional
* `extensions:array` - The list of extensions of WebGL. Optional
* `shaders:number` - The number of shaders in engines. Optional

**Return**

Return new engine instance.

**Example**
```javascript
import {Carem} from '@bapquad/camel'

let engine = new Camel("drawing");

// Print the engine instance
console.log(engine);
```
***
### Properties
#### `id`
Hold the canvas id.

**Value**

The `id` string of the canvas tag.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");

// Print the engine instance
console.log(engine.id);
```
***
#### `element`
Hold the canvas DOM element object.

**Value**

The DOM element object.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");

// Print the engine element
console.log(engine.element);
```
***
#### `gl`
Hold the drawing context object.

**Value**

The drawing context object.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");

// Print the engine instance
console.log(engine.gl);
```
***
#### `context`
Hold the drawing context object.

**Value**

The drawing context object.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");

// Print the engine instance
console.log(engine.context);
```
***
#### `lastTime`
Hold the last time Camel used.

**Value**

The number is present the last time.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");

// Print the engine instance
console.log(engine.lastTime);
```
***
#### `clearColor`
The array holds color which camel use to clear the context. This array has three elements presents for three channels such as R, G, B.

**Value**

The clear color of the drawing context.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");

// Print the engine instance
console.log(engine.clearColor);
```
***
#### `renderHolder`
The array holds renderers camel use to render out from the context. Defaultly, this array has eight elements.

**Value**

The array is present the list of renderers.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");

// Print the engine instance
console.log(engine.renderHolder);
```
***
#### `Digital`
[static] Check in the digital.

**Value**

The digital of engine.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

console.log(Camel.Digital);
```
***
### Methods
#### `width`
Retrieves the width of the canvas element.

**Parameter**
* Has no parameter.

**Return**

Returns the number present the width of canvas.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");

// Print the engine instance
console.log(engine.width());
```
***
#### `GetWidth`
Retrieves the width of the canvas element.

**Parameter**
* Has no parameter.

**Return**

Returns the number presents the width of canvas.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");

// Print the engine instance
console.log(engine.GetWidth());
```
***
#### `height`
Retrieves the height of the canvas element.

**Parameter**
* Has no parameter.

**Return**

Returns the number presents the height of the canvas.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");

// Print the engine instance
console.log(engine.height());
```
***
#### `GetHeight`
Retrieves the height of the canvas element.

**Parameter**
* Has no parameter.

**Return**

Returns the number presents the height of the canvas.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");

// Print the engine instance
console.log(engine.GetHeight());
```
***
#### `GetBrowserWidth`
Retrieves the width of the browser window.

**Parameter**
* Has no parameter.

**Return**

Returns number presents the width of the browser window.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");

// Print the engine instance
console.log(engine.GetBrowserWidth());
```
***
#### `GetBrowserHeight`
Retrieves the height of the browser window.

**Parameter**
* Has no parameter.

**Return**

Returns number presents the height of the browser window.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");

// Print the engine instance
console.log(engine.GetBrowserHeight());
```
***
#### `SizeFitBrowser`
Resize the context so that it is fit to the size of the browser window.

**Parameter**
* Has no parameter.

**Return**

Returns the void value.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");
engine.SizeFitBrowser();
```
***
#### `SetClearColor`
Set clear color for the context.

**Parameters**
* `red:number` - The red channel of color. Required
* `green:number` - The green channel of color. Required
* `blue:number` - The blue channel of color. Required

**Return**

Returns the self engine instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");
engine.SetClearColor(0, 0, 255);
```
***
#### `setBgColor`
Set clear color for the context.

**Parameters**
* `red:number` - The red channel of color. Required
* `green:number` - The green channel of color. Required
* `blue:number` - The blue channel of color. Required

**Return**

Returns the self engine instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");
engine.setBgColor(0, 0, 255);
```
***
#### `BuildScene`
Builds the scene.

**Parameters**
* `renderer:constant` - The renderer used to render the scene. Required
* `startCB:function` - The starting steps of the scene. Required
* `updateCB:function` - The update callback called before rendering. Optional
* `renderCB:function` - The callback called when rendering scene. Optional
* `beforeRenderCB:function` - The callback function executed before rendering. Optional

**Return**

Returns the self engine instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");
engine.SetClearColor(220, 220, 220);
engine.SizeFitBrowser();

let projection = new Camel.Perspective(45, engine.width()/engine.height(), 1, 200);

let camera = new Camel.Camera(
  new Camel.Vec3(0.0, 5.0, 10.0), 
  new Camel.Vec3(0.0, 0.0, 0.0),
  new Camel.Vec3(0.0, 1.0, 0.0)
);

engine.BuildScene(CAMEL_RENDERER_WORLD, function() {
  this.dragon = this.AddChild(new Camel.Model(aMgr.GetAsset('model/model.json')));
  this.dragon.RotateX(-3.14/2);
  this.dragon.SetDiffuseMap(engine.CreateTexture(aMgr.GetAsset('images/Ame.png')));
  this.dragon.onTick(function(dt) {
    this.RotateY(0.0002*dt);
  });
  this.dragon.SetDiffuse(120.0, 120.0, 150.0);
  this.AddLight(new Camel.DirectLight(0.0, 0.7, 1.0));

  this.projection = projection;
  this.camera = camera;
});
```
***
#### `build`
Builds the scene.

**Parameters**
* `renderer:constant` - The renderer used to render the scene. Required
* `startCB:function` - The starting steps of the scene. Required
* `updateCB:function` - The update callback called before rendering. Optional
* `renderCB:function` - The callback called when rendering scene. Optional
* `beforeRenderCB:function` - The callback function executed before rendering. Optional

**Return**

Returns the self engine instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");
engine.SetClearColor(220, 220, 220);
engine.SizeFitBrowser();

let projection = new Camel.Perspective(45, engine.width()/engine.height(), 1, 200);

let camera = new Camel.Camera(
  new Camel.Vec3(0.0, 5.0, 10.0), 
  new Camel.Vec3(0.0, 0.0, 0.0),
  new Camel.Vec3(0.0, 1.0, 0.0)
);

engine.build(CAMEL_RENDERER_WORLD, function() {
  this.dragon = this.AddChild(new Camel.Model(aMgr.GetAsset('model/model.json')));
  this.dragon.RotateX(-3.14/2);
  this.dragon.SetDiffuseMap(engine.CreateTexture(aMgr.GetAsset('images/Ame.png')));
  this.dragon.onTick(function(dt) {
    this.RotateY(0.0002*dt);
  });
  this.dragon.SetDiffuse(120.0, 120.0, 150.0);
  this.AddLight(new Camel.DirectLight(0.0, 0.7, 1.0));

  this.projection = projection;
  this.camera = camera;
});
```
***
#### `OrderRender`
Registry the renderer into Camel render machine.

**Parameter**
* `renderer:constant` - The needle renderer. Required

**Return**

Returns the renderer object. In fail case, it returns `false` value.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");
engine.OrderRender(CAMEL_RENDERER_TEXTURE);
```
***
#### `BuildRender`
Builds the renderer.

**Parameters**
* `shaders:array` - List of shaders used to render the scene. Required
* `constants:object` - The members are constants buffer of shader. Required
* `beforeCB:function` - The callback called when the scene has being rendered.
* `finishCB:function` - The callback called when the scene renders completely.

**Return**

Returns the renderer object. In fail case, it returns `false` value.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");
engine.BuildRender([vs, fs], {
  'positionIn':CAMEL_ATTRIB
  'texCoordIn':CAMEL_ATTRIB
});
```
***
#### `CreateVAB`
Creates the vertex array buffer.

**Parameter**
* `raw:array` - The vertex shader raw data. Required

**Return**

Returns the `WebGLBuffer` instance object.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");
let vab = engine.CreateVAB([...]);
```
***
#### `CreateIAB`
Creates the indices array buffer.

**Parameter**
* `raw:array` - The indices raw data. Required

**Return**

Returns the `WebGLBuffer` instance object.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");
let iab = engine.CreateIAB([...]);
```
***
#### `CreateTexture`
Creates the textures.

**Parameter**
* `asset:object` - The input asset. Required

**Return**

Returns the input asset.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");
engine.CreateTexture(aMgr.GetAsset("image.jpg"));
```
***
#### `GetTexture`
Retrieves the textures from the asset.

**Parameter**
* `asset:object` - The needle asset. Required

**Return**

Returns the texture.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");
let texture = engine.GetTexture(aMgr.GetAsset("image.jpg"));

// Print the texture
console.log(texture);
```
***
#### `CreateRTT`
Creates dynamic textures.

**Parameters**
* `name:string` - The string presents name of the texture. Required
* `width:number` - The number presents the width of the texture. Required
* `height:number` - The number presents the height of the texture. Required
* `red:number` - The red channel of swap color. Required
* `green:number` - The green channel of swap color. Required
* `blue:number` - The blue channel of swap color. Required
* `alpha:number` - The alpha channel of swap color. Required
* `renderer:constant` - The renderer used to render the scene. Required

**Return**

Returns the `WebGLFrameBuffer` instance object.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");
engine.CreateRTT("texName", 255, 255, 255, 0, 0, 100, renderer);
```
***
#### `OpenRTT`
Begin rendering to frame buffer.

**Parameter**
* `buffer:object` - The frame buffer shown as dynamic texture.

**Return**

Returns the void value.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");
engine.OpenRTT(renderer);
```
***
#### `CloseRTT`
Close rendering from frame buffer.

**Parameter**
* Has no parameter.

**Return**

Returns the void value.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");
engine.OpenRTT(renderer);

// Render something at here...
// ...

// Close the framebuffer
engine.CloseRTT();
```
***
#### `GetWGL`
Retrieves the context of canvas which renders to current scene.

**Parameter**
* Has no parameter.

**Return**

Returns the `WebGLRenderingContext` object instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");
let ctx = engine.GetWGL();

// Print the drawing context
console.log(ctx);
```
***
#### `GetContext`
Retrieves the context of canvas which renders to current scene.

**Parameter**
* Has no parameter.

**Return**

Returns the `WebGLRenderingContext` object instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");
let ctx = engine.GetContext();

// Print the drawing context
console.log(ctx);
```
***
#### `Prepare`
The function prepares before cycle.

**Parameter**
* Has no parameter.

**Return**

Returns the void value.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");
engine.Prepare();
```
***
#### `Cycle`
Begin render to frame buffer.

**Parameter**
* `time:number` - The delay time, in the second. Optional

**Return**

Returns the void value.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");
engine.cycle();
```
***
#### `BuildDefault`
Builds default renderer.

**Parameter**
* Has no parameter.

**Return**

Returns the void value.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");
engine.BuildDefault();
engine.Cycle(0);
```
***
#### `ToString`
Retrieves the class name string.

**Parameter**
* Has no parameter.

**Return**

Returns the string presents name of class.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");
engine.BuildDefault();
engine.Cycle(0);
console.log(engine.ToString());
```
***
#### `InstanceOf`
Retrieves the class name string

**Parameter**
* Has no parameter.

**Return**

Returns the string presents name of class.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");
engine.BuildDefault();
engine.Cycle(0);
console.log(engine.InstanceOf());
```
***
#### `Alert`
[static] Popup alert window.

**Parameter**
* `message:string` - The message of alert. Required

**Return**

Returns the input param.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

Camel.Alert("I'm Ready!!!");
```
***
#### `Log`
[static] Log on the param.

**Parameter**
* `input:any` - The value has printed in the console. Required

**Return**

Returns the input param.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

Camel.Log("I'm Ready!!!");
```