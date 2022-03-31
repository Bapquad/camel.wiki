> *Learning more about CamelJS APIs.*

### Functions
#### `Tick`
Tick a frame.

**Parameter**
* `callback:function` - The callback called when run a frame. Required

**Return**

Returns the number present the timer's id.

**Example**
```javascript
import {Tick} from '@bapquad/camel'

let timer;
timer = Tick(function() 
{
  console.log("OK");
});
```
***
#### `Untick`
Untick the timer ID.

**Parameter**
* `timer:any` - The timer ID. Required

**Return**

Returns the number presents the timer's id.

**Example**
```javascript
import {Tick, UnTick as Untick} from '@bapquad/camel'

let timer;

timer = Tick(function() 
{
  console.log("OK");
});

Untick(timer);
```
***
### Classes
CaremJS contains following classes.
* [**`Math`**](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BMath%5D) - List of prototype methods of mathematic.
* [**`Camel`**](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BCamel%5D) - Create new an engine instance. And manipulating the camel engine object.
***
### Namespaces
#### `Camel`
Contains the classes in Camel namespace.
* [**`Vec2`**](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BVec2%5D) - Contains the members and methods calculate vector2D.
* [**`Vec3`**](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BVec3%5D) - Contains the members and methods calculate vector3D.
* [**`Vec4`**](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BVec4%5D) - Contains the members and methods calculate vector4D.
* [**`Quat`**](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BQuat%5D) - Contains the members and methods calculate quaternion.
* [**`Mx22`**](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BMx22%5D) - Contains the members and methods calculate 2x2 matrix.
* [**`Mx23`**](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BMx23%5D) - Contains the members and methods calculate 2x3 matrix.
* [**`Mx33`**](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BMx33%5D) - Contains the members and methods calculate 3x3 matrix.
* [**`Mx44`**](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BMx44%5D) - Contains the members and methods calculate 4x4 matrix.
* [**`Perspective`**](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BPerspective%5D) - Contains the members and methods calculate the perspective of scene and 4x4 matrix too.
* [**`Orthographic`**](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BOrthographic%5D) - Contains the members and methods calculate orthographic and 4x4 matrix.
* [**`Camera`**](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BCamera%5D) - Contains the members and methods manipulate the camera.
* [**`GetHttpRequest`**](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BGetHttpRequest%5D) - Contains the members and methods work with AJAX request.
* [**`AssetManager`**](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BAssetManager%5D) - Load and manage the project's assets such that audios, images, models, request.
* [**`Scene`**](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BScene%5D) - Contains the members and methods manipulate the scene.
* [**`Transform`**](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BTransform%5D) - Contains the members and methods manipulate 4x4 matrix used to transform.
* [**`Geometry`**](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BGeometry%5D) - Contains the members and methods manipulate the geometry.
* [**`Color`**](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BColor%5D) - Contains the members and methods manipulate the color and material.
* [**`Light`**](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BLight%5D) - Manipulating the basic light.
* [**`PointLight`**](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BPointLight%5D) - Manipulating the point light.
* [**`DirectLight`**](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BDirectLight%5D) - Manipulating the direct light.
* [**`Material`**](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BMaterial%5D) - Contains the members and methods manipulate the material.
* [**`Particle`**](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BParticle%5D) - Manipulating the particle object.
* [**`Cell`**](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BCell%5D) - Manipulates the cell object.
* [**`Model`**](https://github.com/Bapquad/camel/wiki/API-Cheat-Sheet-%5BModel%5D) - Contains the members and methods manipulate the 3D model.
***
### Constants
#### `CAMEL_WEBGL`
This is the string contains `'experimental-webgl'`.

**Value**

The string is presents for "experimental-webgl".

**Example**
```javascript
import {CAMEL_WEBGL} from '@bapquad/camel'

console.log(CAMEL_WEBGL);
```
***
#### `CAMEL_SHADER_VERT`
This is the text string which contains for `'x-shader/x-vertex'`. It used to specify the shader type. In this case standing for vertex shader.

**Value**

The string is present for `"x-shader/x-vertex"`.

**Example**
```javascript
import {CAMEL_SHADER_VERT} from '@bapquad/camel'

console.log(CAMEL_SHADER_VERT);
```
***
#### `CAMEL_SHADER_FRAGMENT`
This is the text string which contains for `'x-shader/x-fragment'`. It used to specify the shader type. In this case standing for fragment shader.

**Value**

The string is present for `"x-shader/x-fragment"`.

**Example**
```javascript
import {CAMEL_SHADER_FRAGMENT} from '@bapquad/camel'

console.log(CAMEL_SHADER_FRAGMENT);
```
***
#### `CAMEL_ATTRIB`
This is type of shader varible, In this case standing for attribute variable.

**Value**

Standing for `attribute` variable.

**Example**
```javascript
import {CAMEL_ATTRIB} from '@bapquad/camel'

console.log(CAMEL_ATTRIB);
```
***
#### `CAMEL_UNIFORM`
This is type of shader variale, In this case standing for uniform variable.

**Value**

Standing for `uniform` variable.

**Example**
```javascript
import {CAMEL_UNIFORM} from '@bapquad/camel'

console.log(CAMEL_UNIFORM);
```
***
#### `CAMEL_QUEUE_IMAGE`
This is file type which asset manager queue to import into Camel. In this case, it is type of image. Camel accepts the types: `'.jpg|.png|.gif'`.

**Value**

The number is present the file type.

**Example**
```javascript
import {CAMEL_QUEUE_IMAGE} from '@bapquad/camel'

console.log(CAMEL_QUEUE_IMAGE);
```
***
#### `CAMEL_QUEUE_SOUND`
This is file type which asset manager queue to import into Camel. In this case, it is type of audio. Camel accepts the types: `'.mp3|.wav'`.

**Value**

The number is present file type.

**Example**
```javascript
import {CAMEL_QUEUE_SOUND} from '@bapquad/camel'

console.log(CAMEL_QUEUE_SOUND);
```
***
#### `CAMEL_QUEUE_XHTTP`
This is file type which asset manager queue to import into Camel. In this case, it is type of html.

**Value**

The number present the file type.

**Example**
```javascript
import {CAMEL_QUEUE_XHTTP} from '@bapquad/camel'

console.log(CAMEL_QUEUE_XHTTP);
```
***
#### `CAMEL_QUEUE_VIDEO`
This is file type which asset manager queue to import into Camel. In this case, it is type of video. Camel accepts the types: `'.mp4|.webM'`.

**Value**

The number is present for the file movie types.

**Example**
```javascript
import {CAMEL_QUEUE_VIDEO} from '@bapquad/camel'

console.log(CAMEL_QUEUE_VIDEO);
```
***
#### `CAMEL_CREATE_CELL`
This is a build-in entity creating flag. In this case, it is cell creation.

**Value**

The number is presents creation with cell mode.

**Example**
```javascript
import {CAMEL_CREATE_CELL} from '@bapquad/camel'

console.log(CAMEL_CREATE_CELL);
```
***
#### `CAMEL_CREATE_BOX`
This is a build-in entity creating flag. In this case, it is box creation.

**Value**

The number is presents creation with box mode.

**Example**
```javascript
import {CAMEL_CREATE_BOX} from '@bapquad/camel'

console.log(CAMEL_CREATE_BOX);
```
***
#### `CAMEL_CREATE_SPHERE`
This is a build-in entity creating flag. In this case, it is sphere creation.

**Value**

The number is presents creation with box mode.

**Example**
```javascript
import {CAMEL_CREATE_SPHERE} from '@bapquad/camel'

console.log(CAMEL_CREATE_SPHERE);
```
***
#### `CAMEL_CREATE_CONE`
This is a build-in entity creating flag. In this case, it is cone creation.

**Value**

The number is presents creation with cone mode.

**Example**
```javascript
import {CAMEL_CREATE_CONE} from '@bapquad/camel'

console.log(CAMEL_CREATE_CONE);
```
***
#### `CAMEL_TYPE_OBJECT`
This is a build-in abstractive type assigning flag. In this case, it is object type.

**Value**

The string is present the `"object"` value.

**Example**
```javascript
import {CAMEL_TYPE_OBJECT} from '@bapquad/camel'

console.log(CAMEL_TYPE_OBJECT);
```
***
#### `CAMEL_TYPE_STRING`
This is a build-in abstractive type assigning flag. In this case, it is string type.

**Value**

The string is present the `"string"` value.

**Example**
```javascript
import {CAMEL_TYPE_STRING} from '@bapquad/camel'

console.log(CAMEL_TYPE_STRING);
```
***
#### `CAMEL_TYPE_FUNC`
This is a build-in abstractive type assigning flag. In this case, it is function type.

**Value**

The string is present the `"function"` value.

**Example**
```javascript
import {CAMEL_TYPE_FUNC} from '@bapquad/camel'

console.log(CAMEL_TYPE_FUNC);
```
***
#### `CAMEL_MATH_EPSILON`
This is a Math constant about Epsilon. It has `0.000001` value.

**Value**

The number holds `0.000001` value.

**Example**
```javascript
import {CAMEL_MATH_EPSILON} from '@bapquad/camel'

console.log(CAMEL_MATH_EPSILON);
```
***
#### `CAMEL_IL_FOUR`
This is an input-layout type flag. In this case, it has a layout with four inputs.

**Value**

The `4` value number is present four inputs.

**Example**
```javascript
import {CAMEL_IL_FOUR} from '@bapquad/camel'

console.log(CAMEL_IL_FOUR);
```
***
#### `CAMEL_IL_THREE`
This is an input-layout type flag. In this case, it has a layout with three inputs.

**Value**

The `3` value number is present three inputs.

**Example**
```javascript
import {CAMEL_IL_THREE} from '@bapquad/camel'

console.log(CAMEL_IL_THREE);
```
***
#### `CAMEL_IL_TWO`
This is an input-layout type flag. In this case, it has a layout with two inputs.

**Value**

The 2 value number is present two inputs.

**Example**
```javascript
import {CAMEL_IL_TWO} from '@bapquad/camel'

console.log(CAMEL_IL_TWO);
```
***
#### `CAMEL_IL_ONE`
This is an input-layout type flag. In this case, it has a layout with one input.

**Value**

The `1` value number is present one input.

**Example**
```javascript
import {CAMEL_CREATE_ONE} from '@bapquad/camel'

console.log(CAMEL_CREATE_ONE);
```
***
#### `NULL`
This is a value type flag which presents null value.

**Value**

The `null` value.

**Example**
```javascript
import {NULL} from '@bapquad/camel'

console.log(NULL);
```
***
#### `TRUE`
This is a value type flag which presents true value.

**Value**

The `true` value.

**Example**
```javascript
import {TRUE} from '@bapquad/camel'

console.log(TRUE);
```
***
#### `FALSE`
This is a value type flag which presents false value.

**Value**

The `false` value.

**Example**
```javascript
import {FALSE} from '@bapquad/camel'

console.log(FALSE);
```
#### `INFINITY`
This is a value type flag which presents `-999,999,999` value.

**Value**

The `-999,999,999` value.

**Example**
```javascript
import {INFINITY} from '@bapquad/camel'

console.log(INFINITY);
```
***
#### `UNFINITY`
This is a value type flag which presents `999,999,999` value.

**Value**

The `999,999,999` value.

**Example**
```javascript
import {UNFINITY} from '@bapquad/camel'

console.log(UNFINITY);
```
***
#### `EMPTY`
This is a value type flag which presents `''` value.

**Value**

The empty string value.

**Example**
```javascript
import {EMPTY} from '@bapquad/camel'

console.log(EMPTY);
```
***
#### `UNSET`
This is a value type flag which presents undefined value.

**Value**

The `undefined` value.

**Example**
```javascript
import {UNSET} from '@bapquad/camel'

console.log(UNSET);
```
***
#### `GL_COLOR_BUFFER_BIT`
This is a buffer index which presents number of color bits.

**Value**

The `16384` value is present number of color bits.

**Example**
```javascript
import {GL_COLOR_BUFFER_BIT} from '@bapquad/camel'

console.log(GL_COLOR_BUFFER_BIT);
```
***
#### `GL_DEPTH_BUFFER_BIT`
This is a buffer index which presents number of depth bits.

**Value**

The `256` value is present the number of depth bits.

**Example**
```javascript
import {GL_DEPTH_BUFFER_BIT} from '@bapquad/camel'

console.log(GL_DEPTH_BUFFER_BIT);
```
***
#### `CAMEL_RENDERER_TEXTURE`
It contains a renderer with texture only.

**Value**

A renderer.

**Example**
```javascript
import {CAMEL_RENDERER_TEXTURE} from '@bapquad/camel'

console.log(CAMEL_RENDERER_TEXTURE);
```
***
#### `CAMEL_RENDERER_WORLD`
It contains a renderer with texture, color, material, and light. This one works on PC system.

**Value**

A renderer.

**Example**
```javascript
import {CAMEL_RENDERER_WORLD} from '@bapquad/camel'

console.log(CAMEL_RENDERER_WORLD);
```
***
#### `CAMEL_RENDERER_STANDARD`
It contains a renderer with texture, and color only.

**Value**

A renderer.

**Example**
```javascript
import {CAMEL_RENDERER_STANDARD} from '@bapquad/camel'

console.log(CAMEL_RENDERER_STANDARD);
```
***
#### `CAMEL_RENDERER_CAREM`
It contains a renderer with texture only. This one used to render 2D graphics.

**Value**

A renderer.

**Example**
```javascript
import {CAMEL_RENDERER_CAREM} from '@bapquad/camel'

console.log(CAMEL_RENDERER_CAREM);
```
***
#### `CAMEL_LIGHT_DIRECT`
This is a light type flag which presents for the direct light.

**Value**

The `0` value.

**Example**
```javascript
import {CAMEL_LIGHT_DIRECT} from '@bapquad/camel'

console.log(CAMEL_LIGHT_DIRECT);
```
***
#### `CAMEL_LIGHT_POINT`
This is a light type flag which presents for the point light.

**Value**

The `1` value.

**Example**
```javascript
import {CAMEL_LIGHT_POINT} from '@bapquad/camel'

console.log(CAMEL_LIGHT_POINT);
```
***
#### `CAMEL_STRIKE_ATTRIB`
This is a attribute value which presents for the strike attribute.

**Value**

The `0` value.

**Example**
```javascript
import {CAMEL_STRIKE_ATTRIB} from '@bapquad/camel'

console.log(CAMEL_STRIKE_ATTRIB);
```
***
#### `CAMEL_OFFSET_ATTRIB`
This is a attribute value which presents for the offset attribute.

**Value**

The `0` value.

**Example**
```javascript
import {CAMEL_OFFSET_ATTRIB} from '@bapquad/camel'

console.log(CAMEL_OFFSET_ATTRIB);
```
***
#### `CAMEL_IS_OPERA`
This is a specification variable. In this case, it checks whether the browser is Opera browser.

**Value**

A boolean value.

**Example**
```javascript
import {CAMEL_IS_OPERA} from '@bapquad/camel'

console.log(CAMEL_IS_OPERA);
```
***
#### `CAMEL_IS_FIREFOX`
This is a specification variable. In this case, it checks whether the browser is Firefox browser.

**Value**

A boolean value.

**Example**
```javascript
import {CAMEL_IS_FIREFOX} from '@bapquad/camel'

console.log(CAMEL_IS_FIREFOX);
```
***
#### `CAMEL_IS_SAFARI`
This is a specification variable. In this case, it checks whether the browser is Safari browser.

**Value**

A boolean value.

**Example**
```javascript
import {CAMEL_IS_SAFARI} from '@bapquad/camel'

console.log(CAMEL_IS_SAFARI);
```
***
#### `CAMEL_IS_IE`
This is a specification variable. In this case, it checks whether the browser is IE browser.

**Value**

A boolean value.

**Example**
```javascript
import {CAMEL_IS_IE} from '@bapquad/camel'

console.log(CAMEL_IS_IE);
```
***
#### `CAMEL_IS_EDGE`
This is a specification variable. In this case, it checks whether the browser is EDGE browser.

**Value**

A boolean value.

**Example**
```javascript
import {CAMEL_IS_EDGE} from '@bapquad/camel'

console.log(CAMEL_IS_EDGE);
```
***
#### `CAMEL_IS_CHROME`
This is a specification variable. In this case, it checks whether the browser is Chrome browser.

**Value**

A boolean value.

**Example**
```javascript
import {CAMEL_IS_CHROME} from '@bapquad/camel'

console.log(CAMEL_IS_CHROME);
```
***
#### `CAMEL_IS_BLINK`
This is a specification variable. In this case, it checks whether the browser is Other browser.

**Value**

A boolean value.

**Example**
```javascript
import {CAMEL_IS_BLINK} from '@bapquad/camel'

console.log(CAMEL_IS_BLINK);
```
***
#### `CAMEL_IS_OPERAMINI`
This is a specification variable. In this case, it checks whether the browser is Operamini.

**Value**

A boolean values.

**Example**
```javascript
import {CAMEL_IS_OPERAMINI} from '@bapquad/camel'

console.log(CAMEL_IS_OPERAMINI);
```
***
#### `CAMEL_DEVICE_ANDROID`
This is a specification variable. In this case, it checks whether the device is based on Android running.

**Value**

The boolean value.

**Example**
```javascript
import {CAMEL_DEVICE_ANDROID} from '@bapquad/camel'

console.log(CAMEL_DEVICE_ANDROID);
```
***
#### `CAMEL_DEVICE_BLACKBERRY`
This is a specification variable. In this case, it checks whether the device is based on Blackberry running.

**Value**

A boolean value.

**Example**
```javascript
import {CAMEL_DEVICE_BLACKBERRY} from '@bapquad/camel'

console.log(CAMEL_DEVICE_BLACKBERRY);
```
***
#### `CAMEL_DEVICE_IOS`
This is a specification variable. In this case, it checks whether the device is based on iOS running.

**Value**

A boolean value.

**Example**
```javascript
import {CAMEL_DEVICE_IOS} from '@bapquad/camel'

console.log(CAMEL_DEVICE_IOS);
```
***
#### `CAMEL_DEVICE_IPHONE`
This is a specification variable. In this case, it checks whether the device is iPhone.

**Value**

The boolean value.

**Example**
```javascript
import {CAMEL_DEVICE_IPHONE} from '@bapquad/camel'

console.log(CAMEL_DEVICE_IPHONE);
```
***
#### `CAMEL_DEVICE_IPAD`
This is a specification variable. In this case, it checks whether the device is iPad.

**Value**

The boolean value.

**Example**
```javascript
import {CAMEL_DEVICE_IPAD} from '@bapquad/camel'

console.log(CAMEL_DEVICE_IPAD);
```
***
#### `CAMEL_DEVICE_IPOD`
This is a specification variable. In this case, it checks whether the device is iPod.

**Value**

The boolean value.

**Example**
```javascript
import {CAMEL_DEVICE_IPOD} from '@bapquad/camel'

console.log(CAMEL_DEVICE_IPOD);
```
#### `CAMEL_DEVICE_WINDOWSPHONE`
This is a specification variable. In this case, it checks whether the device is Windows Phone.

**Value**

A boolean value.

**Example**
```javascript
import {CAMEL_DEVICE_WINDOWSPHONE} from '@bapquad/camel'

console.log(CAMEL_DEVICE_WINDOWSPHONE);
```
***
#### `CAMEL_DEVICE_WEBOS`
This is a specification variable. In this case, it checks whether the device is webOS.

**Value**

A boolean value.

**Example**
```javascript
import {CAMEL_DEVICE_WEBOS} from '@bapquad/camel'

console.log(CAMEL_DEVICE_WEBOS);
```
***
#### `CAMEL_DEVICE_MOBILE`
This is a specification variable. In this case, it checks whether the device is mobile.

**Value**

A boolean value.

**Example**
```javascript
import {CAMEL_DEVICE_MOBILE} from '@bapquad/camel'

console.log(CAMEL_DEVICE_MOBILE);
```