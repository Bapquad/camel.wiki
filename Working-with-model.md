> *This guide we understand the geometries and how to work with models in CamelJS library.*

A Model in ***CamelJS*** works like as a particle. It have position, color, and materials.

### Create a Model
You can create a model easily by using
```javascript
...
let p = new Camel.Model(aMgr.GetAsset("model.json"));
...
```
You must be assign the model asset loaded by `AssetManager` into model particle object.
### Manipulating the model
With created model, you can easily access and manipulate it by translating, rotate, scale, and assign texture and materials.
```javascript
p.RotateX(-3.14/2);
p.onTick((dt, particle)
{
  particle.RotateY(0.09*dt);
});
```