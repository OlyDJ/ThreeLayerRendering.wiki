
You must select Focus object and camera (or leave it blank and active camera will be used instead), if you are going to split objects. After splitting, you will be able to use View Layers interface. Otherwise press "Just use View Layers" button (Note that you will not be able to Split Objects later).

![TLR_Doc_00](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/3d53ca28-4a57-46f8-9eed-75121e306a90)

## Split Objects

![TLR_Doc_01](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/a236fe21-31f0-4f0a-aca5-ac811ea0fbed)

Once focus is selected, Split Objects panel will be visible, and View Layers will temporarily disappear (don't worry, it will be available after first Split Objects process). 

![TLR_Doc_02](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/c7c9ec34-9f59-4e0a-b1c0-320c087f5b99)

"Clean unused data" does exactly that. For objects with Geometry Nodes, and with Instances On Points node/s in the root of the node tree, use Smart Geo Nodes option (Instead of deleting geometry, it will prevent to create that instances)

Now select the objects or a collection you want to split (for this example I will choose a collection), and press "Process selected collection".

![TLR_Doc_03](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/3b90539b-c7eb-469c-b8a4-d6faf8a8717f)

As you can see, selected collection had been disabled, and TLR has created a new collection. Inside of it, there are 4 objects (TLR internal objects) and 3 collections (Background, Focus and Foreground). Inside all of them, we find the selected collection.

Now I select another collection that contains objects with Geometry Nodes, and "Instances on Points" node in the root of the node tree. TLR will determine if it can process them with "Smart Geometry Nodes" option, and it will be available only for those. 

![TLR_Doc_04](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/6ac28ae8-0c8c-4747-a62d-0e4ec40f2a8b)

On the first "Split Objects" process, you will see some new panels. 

This is basically what is happening right now:

![TLR_Doc_07](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/4ff2f529-ae7e-4275-9f40-281c6222af4c)

We have a camera (Red), a focus object (Blue), a foreground (Green) and a background (Purple). The foreground is connected to the camera and to the focus, so it will grown or screw based on the distance between them along the animation.

### Split Settings

Use this option in case of wrong domain (Geometry Nodes objects are not affected by this option). Select an object that had been already process, and you will be able to change its domain type.

![TLR_Doc_05](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/62dbaae0-6159-4143-8eab-e55acacfd0b2)

### Foreground Settings

We can scale "Foreground Width" area to fit our needs on each camera by animating this setting. There is a internal object placed 50m under the camera (Mask_Foreground), TLR detects our processed objects with it. If one of them has 60m, it could interfere and the split would be wrong. Use "Location Z" option if you see wrong behavior on Foreground/Background areas. 

![TLR_Doc_06](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/f0951a91-7dd5-4e08-8dfd-614296565605)

### Focus Settings

Change Focus location X and Y, and scale X and Y. Both Z values have same purpose as in Foreground Settings. This options are animatable too, so we can adapt Focus on each camera. 

![TLR_Doc_08](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/00649f16-b181-4c6f-b558-be66181035ef)

### Culling Settings

This is the scene without Culling:

![TLR_Doc_09](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/7b46e0c7-a992-4bff-82e7-679ad801267e)

And this is with Culling enabled:

![TLR_Doc_10](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/3062ac85-c045-4f3b-9b3a-59c40b949de0)

Just a moment after enabling Culling you will get smooth Blender interface (Depending on the project size, of course).

We can now adjust the camera side width, the front side width, the location and the scale of the mask. And again, fully animatable, so if Camera and Focus are animated, Background and Foreground areas will change.

![TLR_Doc_11](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/10fb19e6-0896-49e1-8035-284c1e22e8d5)

## View Layers

Enable View Layers feature anytime you want by pressing "Create View Layers" button. TLR will create a new View Layer for TLR Background, Foreground and Focus collections. They are already adjusted to "affect" and "holdout" each other.

![TLR_Doc_12](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/b5e2b1af-f2ac-4a81-876c-9875e67a5d51)

View Layers settings now are visible, and we can start working with layers. 

First we have "Create View Layer from collection" (or objects) button. If you select a collection or an object (the clouds for example), this option will create a new View Layer with its name.

![TLR_Doc_13](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/da1c2a22-ac40-426c-9668-a73edeb92b94)

Next we have the View Layers list. We can filter TLR layers with "Show only TLR layers" button. All the items have buttons to "Exclude", "Open" and "Remove" ("Open" and "Remove" are only visible if the item is selected).

![TLR_Doc_14](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/7952c929-f055-4424-94f7-868501307008)

### Change View Layers order

"Move up" and "Move down" buttons appear under the list ONLY if "Show only TLR layers" is disabled. With them we can change View Layers order (Note that while changing all other options are gone, they will be back after "Applying" or "Cancel" new order).

![TLR_Doc_15](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/ba0736d2-0f61-43fb-9c00-00d40f843a65)

Depending on the amount of layers, and the project size, it can take a while to finish (over 60 secs in this project and computer).

![TLR_Doc_16](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/0cc1a8b5-9861-450c-9a2c-ad795cb21e9c)

Ok! For those of you that are newbies or with low experience: just do not look or interact with Outliner or Properties panels. 

For the rest: remove or stretch those panels to get rid of the collections, objects, passes, etc. options. We don't need them anymore, and they will mess up your head. Believe me, I've been there for 2 weeks (And I created it!!).

Back to the list... When you select an item, the next options will change accordingly. We can set passes for the selected item, without actually changing the current View Layer. 

![TLR_Doc_17](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/898875b0-8fe7-4338-8b33-6268340eef1e)

Once you end up splitting, enable View Layers, and press Create View Layers button. Background, Foreground and Focus View Layers will be created. You can now select any object or collection and press View Layer from Collection (or object), which will create a new one named as the collection or the active object. 

![tlr2_4](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/c0a32d4a-0c5c-475d-a390-6f64bd7833a1)

By selecting any View Layer, you will be able to switch to it, or enable/disable Use for rendering. There is no need to switch between View Layers. By enabling Show View Layers Passes you will be able to enable/disable passes for selected View Layer, again without having to switch to other View Layers.

![tlr2_5](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/2b2edcd8-25b1-4aec-9c17-acb436a32ea3)

Show View Layer Collections will present you a collections list. Select the View Layer you want to change, and you can enable/disable collections, as well as make them Holdout or Indirect Only for that selected View Layer. And again, without having to switch between View Layers.

![tlr2_6](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/5c355060-fe4e-4d87-b951-39f558a39e7c)

Thats all!
