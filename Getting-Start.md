> *This guide we take how to start the project with CamelJS library.*

### Prerequirements
First, the our project need ***NodeJS*** and ***NPM***. You can search on internet for these tools.

Second, our project need to have a bundler used to build our application. Recommendation for ***ParcelJS***, 
you can download and install it at [here](https://parceljs.org/).

### Create new a project
Now, we create new a project by using.
```
npm init -y
```
It's generate a file named with *package.json*, let's open it, and modify the `script` section like as following
```javascript
{
  ..., 
  "scripts": {
    "dev": "parcel index.html",
    "build": "parcel build src/app.js"
  },
  ...
}
```
Then, you can remove the `main` section in *package.json* file for bundling this package.
```javascript
{
  ..., 
  "main": "index.js",    // Remove this line
  ...
}
```

Next, If you haven't setup ***ParcelJS***, You can install it by using.
```
npm install --save-dev parcel
```
Next, we install the ***CamelJS*** by typing the following command into your terminal.
```
npm install --save @bapquad/camel
```
Next, come back to the top folder of the project, we create a *index.html* file with following contents.

```html
<!DOCTYPE html>
<html>
<head>
<style type="text/css">
html, body 
{
  margin: 0;
  padding: 0;
}
</style>
</head>
<body>
  <canvas id="drawing" width="320" height="480">
    Your browser hasn't supported the canvas. Get to update your browser.
  </canvas>
  <script src="./dist/app.js"></script>
</body>
</html>
```
Then, with the top folder of the project, we create a folder and rename it with *src*. 
In this folder *src*, we creates a empty file with name is *app.js*.

Now, our project have following construct.
```
./node_modules
./src
  |--app.js
./index.html
./package.json
./package-lock.json
```
### Cycle the engine
Next, let's open *./src/app.js* file to your editor, and modify it's content like as following.
```javascript
import {Camel} from '@bapquad/camel'

let engine = new Camel("drawing");
engine.setBgColor(128.0, 128.0, 128.0);
engine.cycle(1000);
```
Then, try to build and test your application by using
```
npm run build
```
After completely build, let's run the following command to serve your application.
```
npm run dev
```
And now, on the browser. go to the address http://localhost:1234, and you can see the rectangle with gray color.

### Make animation with frames
For making the animation your frames, let's open the ./src/app.js file and modify it's content like as following
```javascript
import {Camel, Tick, UnTick as Untick} from '@bapquad/camel'

let engine = new Camel("drawing");
engine.setBgColor(128.0, 128.0, 128.0);

let timer;
let frame = function(dt) 
{
  engine.cycle(dt);
  return Tick(frame);
};
timer = frame(0);
```
Then, let's try build your application again one more time, and test it on your browser.

Now keep the result we created to make the start source for next lession and done.

Good luck, see you at another guide.