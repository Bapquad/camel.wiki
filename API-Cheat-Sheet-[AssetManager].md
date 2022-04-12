> *Load and manage the project's assets such that audios, images, models, request.*

**Parameter**
* `imgExt:string` - The string presents the extensions of the image.
* `sndExt:string` - The string presents the extensions of the sound.
* `xhrExt:string` - The string presents the extensions of the xhttp.
* `vidExt:string` - The string presents the extensions of the video.

**Return**

Returns new `AssetManager` instance.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let aMgr = new Camel.AssetManager("jpg|png|gif");

// Print the asset manager
console.log(aMgr);
```
***
### Properties
#### `queueType`
* Holds the array of asset types.

**Value**

The `array` contains asset types.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let aMgr = new Camel.AssetManager("jpg|png|gif");

// Print the asset types
console.log(aMgr.queueType);
```
***
#### `errorCount`
Holds the number of errors had counted.

**Value**

The number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let aMgr = new Camel.AssetManager("jpg|png|gif");

// Print the error count
console.log(aMgr.errorCount);
```
***
#### `successCount`
The number of successful loaded assets had counted.

**Value**

The number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let aMgr = new Camel.AssetManager("jpg|png|gif");

// Print the count
console.log(aMgr.successCount);
```
***
#### `assetList`
Holds the array of assets completely loaded.

**Value**

The array of asset.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let aMgr = new Camel.AssetManager("jpg|png|gif");

// Print the list of assets
console.log(aMgr.assetList);
```
***
### Methods
#### `GetErrorNumber`
Retrieves the number of errors had counted.

**Parameter**
* Has no parameter.

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let aMgr = new Camel.AssetManager("jpg|png|gif");

// Print the number of errors
console.log(aMgr.GetErrorNumber());
```
***
#### `GetSuccessNumber`
Retrieves the number of assets had completely loaded.

**Parameter**
* Has no parameter.

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let aMgr = new Camel.AssetManager("jpg|png|gif");

// Print the number of assets
console.log(aMgr.GetSuccessNumber());
```
***
#### `GetAssetList`
Retrieves the list of loaded assets.

**Parameter**
* Has no parameter.

**Return**

Returns the array.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let aMgr = new Camel.AssetManager("jpg|png|gif");

// Print the list of assets
console.log(aMgr.GetAssetList());
```
***
#### `IsComplete`
Retrieves the flag which specifies whether the progress had completed or not.

**Parameter**
* Has no parameter.

**Return**

Returns the boolean value.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let aMgr = new Camel.AssetManager("jpg|png|gif");

// Print the is complete
console.log(aMgr.IsComplete());
```
***
#### `GetProgress`
Retrieves the number of percent which specifies asset loading progress.

**Parameter**
* Has no parameter.

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let aMgr = new Camel.AssetManager("jpg|png|gif");

// Print the asset manager
console.log(aMgr.GetProgress());
```
***
#### `ParseExt`
Retrieves the string presents the asset extension.

**Parameter**
* `path:string` - The asset path. Required

**Return**

Returns the string.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let aMgr = new Camel.AssetManager("jpg|png|gif");

// Print the asset manager
console.log(aMgr.ParseExt("path/asset-example.jpg"));
```
***
#### `GetType`
Retrieves the number presents the asset type.

**Parameter**
* `path:string` - The asset path. Required

**Return**

Returns the number.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let aMgr = new Camel.AssetManager("jpg|png|gif");

// Print the asset type
console.log(aMgr.GetType("path/asset-example.jpg"));
```
***
#### `IsQueued`
Returns the number, `-1` value if had not queued or index of position if had queued.

**Parameter**
* `path:string` - The asset path. Required

**Return**

Returns the number, `-1` value if had not queued or index of position if had queued.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let aMgr = new Camel.AssetManager("jpg|png|gif");

// Print the result
console.log(aMgr.IsQueued("path/asset-example.jpg"));
```
***
#### `QueueFile`
Queues the file from the specified path into the `AssetManager`.

**Parameter**
* `path:string` - The asset path. Required

**Return**

Returns the void value.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let aMgr = new Camel.AssetManager("jpg|png|gif");
aMgr.QueueFile("path/img001.jpg");
aMgr.QueueFile("path/img002.jpg");
aMgr.QueueFile("path/img003.jpg");
```
***
#### `QueueDownloadFile`
Downloads the asset file from the `AssetManager`.

**Parameters**
* `index:number` - The position of the asset path. Required
* `type:string` - The asset type. Required

**Return**

Returns the void value.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let aMgr = new Camel.AssetManager("jpg|png|gif");
aMgr.QueueFile("path/img001.jpg");
aMgr.QueueFile("path/img002.jpg");
aMgr.QueueFile("path/img003.jpg");
aMgr.QueueDownloadFile(0, CAMEL_QUEUE_IMAGE);
```
***
#### `QueueDownloadAll`
Downloads the asset files of all from the `AssetManager`.

**Parameter**
* Has no parameter.

**Return**

Returns the void value.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let aMgr = new Camel.AssetManager("jpg|png|gif");
aMgr.QueueFile("path/img001.jpg");
aMgr.QueueFile("path/img002.jpg");
aMgr.QueueFile("path/img003.jpg");

// Download assets
aMgr.QueueDownloadAll();
```
***
#### `GetAsset`
Retrieves the asset file from the `AssetManager`.

**Parameter**
* `asset:string` - The asset path. Required

**Return**

Returns the object presents asset.

**Example**
```javascript
import {Camel} from '@bapquad/camel'

let aMgr = new Camel.AssetManager("jpg|png|gif");
aMgr.QueueFile("path/img001.jpg");
aMgr.QueueFile("path/img002.jpg");
aMgr.QueueFile("path/img003.jpg");

...
console.log(aMgr.GetAsset("path/img001.jpg"));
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

let aMgr = new Camel.AssetManager("jpg|png|gif");

// Print the class name
console.log(aMgr.ToString());
```
Using as static method.
```javascript
import {Camel} from '@bapquad/camel'

// Print the class name
console.log(Camel.AssetManager.ToString());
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

let aMgr = new Camel.AssetManager("jpg|png|gif");

// Print the class name
console.log(aMgr.InstanceOf());
```