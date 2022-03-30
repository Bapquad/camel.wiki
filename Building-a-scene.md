> *This guide we learn how to build the scene with CamelJS library.*

A scene need to have a projection and a camera used to view the viewport.

### Create a projection
You can create a projection easily by using
```javascript
// Create a projection.
let ratio = engine.width()/engine.height();
let projection = new Camel.Perspective(30, ratio, 1, 100);
```
Projection have relative to width and height of the the viewport. The ratio of the viewport computed with the width and the height of the canvas element.
### Create a camera
A camera computed by three vectors such that eye-position, look-direction and up-direction.
```javascript
// Create a camera.
let e = new Camel.Vec3(0.0, 4.0, 10.0);
let l = new Camel.Vec3(0.0, 2.0, 0.0);
let u = new Camel.Vec3(0.0, 1.0, 0.0);
let camera = new Camel.Camera(e, l, u);
```
After initialize a camera, you can access it's component like as following
```javascript
concole.log(camera.eye);
concole.log(camera.look);
concole.log(camera.up);
```
It's component is 3D vector. Allow you easily translate and manipulate by 3D vector mathematics.

Finally, when have enought both of projection and camera, we builts the first scene.
### Building the scene
Making the scene easily by using
```javascript
engine.build((scene) => {
  // Start here ...
  scene.projection = projection;
  scene.camera = camera;
});
```
We must be assign the projection and camera to the scene like as above code. Unless the viewport isn't show or even system meets some errors about shaders.