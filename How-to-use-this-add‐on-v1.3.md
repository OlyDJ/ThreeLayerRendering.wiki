
You must select Focus object and camera (or leave it blank and active camera will be used instead), if you are going to split objects. After splitting, you will be able to use View Layers interface. Otherwise press "Just use View Layers" button (Note that you will not be able to Split Objects later).

![TLR_Doc_00](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/3d53ca28-4a57-46f8-9eed-75121e306a90)

If you just want to use View Layers interface skip "Split Objects" section: [View Layers](https://github.com/OlyDJ/ThreeLayerRendering/wiki/How-to-use-this-add%E2%80%90on-v1.3#view-layers)

Or if you just want to auto-compose EXR files skip "Split Objects" and "View Layers" sections: [Composition Nodes](https://github.com/OlyDJ/ThreeLayerRendering/wiki/How-to-use-this-add%E2%80%90on-v1.3#create-composition-node)

## Split Objects

![TLR_Doc_01](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/a236fe21-31f0-4f0a-aca5-ac811ea0fbed)

Once focus is selected, Split Objects panel will be visible, and View Layers will temporarily disappear (don't worry, it will be available after first Split Objects process). 

![TLR_Doc_02](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/c7c9ec34-9f59-4e0a-b1c0-320c087f5b99)

"Clean unused data" does exactly that. For objects with Geometry Nodes, and with Instances On Points node/s in the root of the node tree, use Smart Geo Nodes option (Instead of deleting geometry, it will prevent to create that instances)

Now select the objects or a collection you want to split (for this example I will choose a collection), and press "Process selected collection".

![TLR_Doc_03](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/3b90539b-c7eb-469c-b8a4-d6faf8a8717f)

As you can see, selected collection had been disabled, and TLR has created a new collection. Inside of it, there are 4 objects (TLR internal objects) and 3 collections (Background, Focus and Foreground). Inside all of them, we find the selected collection.

Now I select another collection that contains objects with Geometry Nodes, and "Instances on Points" node in the root of the node tree. 

You can process any type of object at the same time, TLR will process each object with its own method. But always try to keep your scene organized, is key!

![TLR_Doc_04](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/6ac28ae8-0c8c-4747-a62d-0e4ec40f2a8b)

On the first "Split Objects" process, you will see some new panels (Split, Foreground, Focus and Culling settings). 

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

If "Split Objects" had been used, enable View Layers feature anytime you want by pressing "Create View Layers" button. TLR will create a new View Layer for TLR Background, Foreground and Focus collections. They are already adjusted to "affect" and "holdout" each other.

Otherwise, after pressing "Just use View Layers" button TLR will create a new collection, and a new View Layer duplicating the current one. 

(Note that in this tutorial I've used "Split Objects", if not, "TLR" and "TLR - Split Objects" panels will not be visible.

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

### View Layers workflow

Ok! For those of you that are newbies or with low experience: just do not look or interact with Outliner or Properties panels. 

For the rest: remove or stretch those panels to get rid of the collections, objects, passes, etc. options. We don't need them anymore, and they will mess up your head. Believe me, I've been there for 2 weeks (And I created it!!).

Back to the list... When you select an item, the next options will change accordingly. We can set passes for the selected item, without actually changing the current View Layer. 

![TLR_Doc_17](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/898875b0-8fe7-4338-8b33-6268340eef1e)![TLR_Doc_18](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/e875a14c-93d2-4558-8869-7faeacb9b9e4)

All passes settings are here, so the amount of time and system resources to configure an scene is way better.
 
![TLR_Doc_19](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/10afe290-a2ad-4465-89b5-74520925bd77)

### View Layers collections

"Show View Layer Collections" will present you a collections list (similar to Outliner) that works exactly as Passes: Select an item in View Layers list, and set its collections options.

![TLR_Doc_20](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/b97b6a60-9113-4344-912b-f2c5acd81971)

There are buttons to "Expand all" and "Collapse all" collections with children.

![TLR_Doc_21](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/60fddafb-0d0d-456a-a1a3-e1aa9b402a56)![TLR_Doc_22](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/26e19796-3670-4f5d-a0cd-4468205b83a9)

## Create Composition node

Finally we have "Create Composition node" panel. 
There are 2 ways to use this feature:

1. Render at least the first image of the animation.

2. Or (in any project, even a new one) select the first image of an EXR sequence you want to compose.

![TLR_Doc_1 5 1_28](https://github.com/user-attachments/assets/38f47cec-fcf7-4d98-93d6-ed10c2730e98)

### Render first image method

Before starting, make sure "OpenEXR MultiLayer" is set as the output format under Output > Output > File Format in Properties:

![OpenEXR-MultiLayer-Highlight](https://github.com/user-attachments/assets/723b489c-3737-4d05-a9a1-98864737d0d5)

Setting a (lossless) compression codec is recommended, but not required.

Once at least the first frame of an animation is rendered, TLR will detect it and enable the "Create Composition node" button. 
NOTE: Rendered image must have the same layers as your project. And the order is taken from View Layers order.

![TLR_Doc_1 5 1_29](https://github.com/user-attachments/assets/0b39b88e-fd0d-41ea-8dcd-016218f7ade7)

After pressing it, you can select if you want "Light Correction node", "Glare node", "Lens Distortion node", "Tonemap node", "Film Grain node" and/or "Vignette node". Those nodes will be placed at the end, affecting all layers.

![TLR_Doc_28](https://github.com/user-attachments/assets/f3def35a-2a35-442e-b0c3-9b81fbc84064)

Now in Composition Editor you will find a group named as the rendered image.

![TLR_Doc_1 5 1_31](https://github.com/user-attachments/assets/18315cab-0ee6-4bf8-aa68-0298accda499)

All layers and its passes (Diffuse, Glossy, Transmission, including Direct, Indirect and Color) had been mixed to compose the final image. All nodes of each layer are framed, and frames have different colors. Perfect point to start compositing.

![TLR_Doc_1 5 1_32](https://github.com/user-attachments/assets/e6eece33-b989-4d09-9366-6b731c66fdf3)

Effect nodes have some basic settings (there will be more Effect nodes in future releases).

![TLR_Doc_29](https://github.com/user-attachments/assets/f2f07459-4928-47ac-911b-e76bb21e62fa)

TLR will mix all passes (Direct, Indirect and Color) of Diffuse, Glossy and Transmission, as well as Emission and Environment of each layer if they exists.

![TLR_Doc_30](https://github.com/user-attachments/assets/78d3c8c1-709a-44eb-a28a-96b2be2a0866)

### Select EXR image method

On any project, even a new one, select first EXR image of the sequence you want to compose in "Composition Node" panel.

![TLR_Doc_1 5 1_35](https://github.com/user-attachments/assets/80fd8124-5222-4b51-aa65-a090593b7c78)

You can change the order if you want.

![TLR_Doc_1 5 1_36](https://github.com/user-attachments/assets/8331ea81-fef7-41c1-83c0-a9c4fdece63b)

Press "Create Composition node" button, and select if you want "Light Correction node", "Glare node", "Lens Distortion node", "Tonemap node", "Film Grain node" and/or "Vignette node". Those nodes will be placed at the end, affecting all layers.

![TLR_Doc_28](https://github.com/user-attachments/assets/f3def35a-2a35-442e-b0c3-9b81fbc84064)

Now in Composition Editor you will find a group named as the rendered image. All layers and its passes (Diffuse, Glossy, Transmission, Volume, including Direct, Indirect and Color) had been mixed to compose the final image. All nodes of each layer are framed, and frames have different colors. Perfect point to start compositing.

![TLR_Doc_1 5 1_38](https://github.com/user-attachments/assets/82ce38f1-200c-4b4d-927f-babc1ba17e70)

Effect nodes have some basic settings (there will be more Effect nodes in future releases).

![TLR_Doc_29](https://github.com/user-attachments/assets/f2f07459-4928-47ac-911b-e76bb21e62fa)

TLR will mix all passes (Direct, Indirect and Color) of Diffuse, Glossy and Transmission, as well as Emission and Environment of each layer if they exists.

![TLR_Doc_30](https://github.com/user-attachments/assets/55042ada-2c72-45d4-8b13-b44656bc87d1)

Thats all!




