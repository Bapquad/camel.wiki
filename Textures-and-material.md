> *This guide we understand the textures and materials with CamelJS library.*

Currently ***CamelJS*** support the material with textures. We need to have a texture for model.

### Create a texture
In ***CamelJS***, texture created by using
```javascript
let texture = engine.CreateTexture(aMgr.GetAsset("r22.png"));
```
For creating a texture we need to have an image asset. Then assign this asset to texture like as above code.
### Assign an exist texture
With a created texture at above, now we would assign it to the particle by using `SetDiffuseMap` method.
```javascript
p.SetDiffuseMap(texture);
```
Easily and done creating and assign a texture to the model particle.