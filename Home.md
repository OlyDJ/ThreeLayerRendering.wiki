## Three Layer Rendering - Blender Add-on

Automatically splits geometry into three different view layers (Background, Foreground and Focus), giving the ability to do professional renderings in just a few seconds by pressing 2 buttons. It works by measuring distance between the camera and the selected focus object, so it doesn't matter if the focus object has animation. And it works with timeline camera markers.

Press a button to split objects or collections, and press another button to create the View Layers. Once you have all your objects and collections processed, you will find an interface to setup each view layer with its passes and the collections directly, without the need to switch between them (which is a waste of time sometimes).

TLR splits meshes, surfaces, meta-balls and texts. For objects with Geometry Nodes, there is Smart Geo Nodes option, which will try to find the "first" Instances On Points node, and connect a group to its Selection input socket. I've not found a way to know which Instance On Points node is the correct if it is not in the root of GN modifier, so if that node is anywhere else (a group inside the node tree) this method will not work. It is better for performance to not create some instances, instead of deleting them later. 

### Features

Support for Blender 4 +

- Splits geometry into 3 different layers (Background, Foreground and Focus).
- Creates View Layers for each one automatically. 
- Custom camera, or active camera (with timeline markers).
- Option Smart Geo Nodes, for objects with geometry nodes and Instances On Points nodes in root of the node tree (It will save a lot of resources and improve performance, if that's the case).
- Option to change the mask domain (Point, Edge, Face, Spline and Instance) for objects with GN and without Instances On Points in the root.
- Option to change Foreground width.
- Option to change Focus object location, rotation and scale. (Use this settings, do not try to move TLR Focus object manually!)
- Option to change Masks Z location (which depending on the total height of your scene can be useful). 
- Option to create a new View Layer for selected objects or active collection with just one click.
- Interface to switch between View Layers options directly, without actually change the active View Layer (which is time and resource saving, depending on the project).
- Option to exclude View Layers directly.
- Option to set Active View Layer.
- Change View Layer passes directly.
- Change Exclude, Hide In Viewport, Holdout and Only Indirect of any collection directly.
- Option to show only TLR View Layers.
- Option to show only TLR collections.

### [Links](https://github.com/OlyDJ/ThreeLayerRendering/wiki/Links):


Video - 


### Why I created TLR?

It had been a long time since I asked myself: How the hell professional studios render the scenes? Of course it's all about layers. The more splited the objects, the more control you will have. Even knowing how to render different objects in layers with Blender, It was very hard to do it and get a decent composition later. What I learned is that to make it work properly, we must render almost each object on the scene in different layers. 

Well, it is not true. We can tweak some stuff, to get something similar to that professional renders, so I decided to create TLR.

### [How to use this add-on](https://github.com/OlyDJ/ThreeLayerRendering/wiki/How-to-use-this-addon):

Select Focus object, select camera (or active camera will be used instead).

![Pic1](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/f02d14c9-cff9-4933-84c4-ea1c0376d9a3)

Select the objects you want to split (or a collection), and press Process button.

![Pic2](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/bf2d9ce2-b1d9-4b5a-a992-b0d06e16a385)

For objects with Geometry Nodes and with Instances On Points nodes in the root of the node tree, use Smart Geo Nodes option.

![Pic3](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/cba7dd9e-f9cc-421c-be9d-365913161abd)

Once you end up splitting, press Create View Layers button.

![Pic4](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/088b4761-41ad-4324-a3ed-f01207ca9cc1)

Now you can render.

All View Layers related settings for the final render will be available without actually switching between them. 

![Pic5](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/09296381-5125-48f0-be12-b22a95b8d5b1)

Thats all!

### [How to install this add-on](https://github.com/OlyDJ/ThreeLayerRendering/wiki/How-to-install-this-addon):

- Download the zip file.
- Open Blender and go to Edit - Preferences
- Go to Add-ons Tab.
- Press Install button, and search for the downloaded zip file.
- Select it and press Install
- Just click the box to enable it and you are ready to go.

Enjoy it!!!



