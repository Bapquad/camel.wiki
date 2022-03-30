> *This guide we learn how to work with asset manager.*

### Create `AssetManager` instance
First, we need to create an asset manager.
```javascript
let aMgr = new AssetManager("png|jpg", "", "json");
```
We would load the model and texture image.
### Queue the assets
Next we would give the assets to queue list.
```javascript
aMgr.QueueFile("model.json");
aMgr.QueueFile("r22.png");
```
Finally, we go to load the asset to application.
```javascript
aMgr.QueueDownloadAll();
```
### Animation the progress
If you want to make the animation for loading progress, let's add following code to your script
```javascript
let load = function(dt) 
{
  if(aMgr.IsComplete()) 
  {
    Untick(timer);
    console.log("Load complete");
    timer = cycle(0);
    return;
  }
  console.log("Loading...");
  return Tick(load);
};
```
On above code, we would use `IsComplete` function check the loading is complete or not. If completely loaded, 
our code jump to to the cycle the application.