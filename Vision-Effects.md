# Vision Effects

There are three types of vision effects: renderer effects, material effects, and skybox effects. However, they all live under the same enum: `VisionEffects`. The difference between them is the type of controller that controls the effects. Renderer effects are applied to the camera. Material Effects are applied to environment objects in the scene and controlled by the `MaterialController.cs` script on the object. Skybox effects are applied to the skybox material and are controlled by the `SkyboxController.cs` script. An example of a renderer effect is colorblindness. An example of material effects is UV, since the amount of UV emitted is different on a per-object basis. All material effects inherit from the MaterialEffect.cs class. If there are several of the same type of effects, they are applied in the order set in inspector list of effects on the `AnimalVision.cs` script. 

Checklist for creating new vision effects can be found [here](https://github.com/dali-lab/tarsier-v2/wiki/Creating-New-Vision-Effects-and-Movements).

## Material Effects

### UV
The UV false color effect is a per-object effect. It takes the original color of a material and creates a new false color by getting rid of the old color's red channel, swapping the green channel value into the red channel, swapping the blue channel into the green channel, and inputting the UV amount (adjustable per object) into the new color's blue channel. `UV.cs` will go through the game object recursively and change all of the materials to UV false coloring. If it finds a `UV.cs` script on a child object, it will use the parameters on the child's `UV.cs` script instead for the child object's renderer. If your material uses a texture, it will go through the texture pixel-by-pixel, generate a texture that has the false-color effect applied, and switch out the texture for the newly generated texture.

**A note on shaders:** Shaders use various property names internally for the settings that you can set in the inspector. For the regular URP Unity materials, the property name for the base color and base texture is `_BaseColor` and `_BaseTexture` respectively. `UV.cs` uses these shader property names and shader property colors to find the proper texture and color to change. If you are using another shader, this might not be the property name for the base color and base texture. If that is the case, you should modify the `Shader Base Color` and `Shader Base Texture` properties in the inspector to the appropriate names.

#### Parameters
* `UV Amount`: amount of UV emitted by this object
* `Shader Base Color`: the shader property name of the color that you want to be modified
* `Shader Base Texture`: the shader property name of the texture that you want to be modified. May not apply if your material does not use a texture.

#### Usage
Add `UV` to vision effects of the `AnimalVision.cs` scripts on the Animal prefab(s) that you want the UV effect for. On the object that you want to apply the UV effect, make sure you have attached a `MaterialController.cs` script. Then, attach a `UV.cs` script and adjust the parameters. If you wish to have specific parameters for a child object, attach a `UV.cs` script on the child object. These parameters will be used for the child object in place of the parameters set on the parent.

### Material Swap
In the inspector, you can link what materials a material should swap to given an animal. `MaterialSwap.cs` will go through the game object recursively to find any instances of a material and swap it for the appropriate material given an animal type. If the material is not listed in the inspector, it will switch back to the original material.

#### Parameters
* `Material Groups`: a list of associated materials. Each list item comprises of:
  * `originalMaterial`: the original material 
  * `MaterialsToSwap`: A list of `MaterialAnimal` objects containing the materials that should be swapped in place of the original material when a certain animal is switched to.

#### Usage
 Add `MaterialSwap` to vision effects of the `AnimalVision.cs` scripts on the Animal prefab(s) that you want the material swap effect applied for. On the object that you want to apply the MaterialSwap effect, make sure you have attached a `MaterialController.cs` script. Then, attach a `MaterialSwap.cs` script and link the materials and animals.

## Renderer Effects

### Colorblind
TODO: Fill this out

Uses a shader to apply a colorblind effect as a renderer effect. The type of colorblindness can be adjusted. 

#### Usage
Add `Colorblindness` on the Animal prefab(s) that has colorblindness. Select the type of colorblindness that the animal has.

## Skybox Effects

### Material Swap
Swaps the skybox material for another material given a certain animal.

#### Usage
Under the `Skybox` section of the `AnimalVision.cs` script, add `MaterialSwap` to the list of effects. Then choose the material you want to be swapped in when that particular animal is switched in.

### UV
Changes the skybox material to have UV false color. 

#### Usage
Under the `Skybox` section of the `AnimalVision.cs` script, add `UV` to the list of effects. Then select the amount of UV the skybox has, as well as the `Shader Base Color` (the shader property name of the color that you want to be modified) and `Shader Base Texture` (the shader property name of the texture that you want to be modified. May not apply if your material does not use a texture.)


