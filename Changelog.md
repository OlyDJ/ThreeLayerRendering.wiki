# Three Layer Render

1.0.0

- Initial release.

---------------

1.0.1

- Fixed: Blender crashes randomly when opening Blend files that have TLR enabled.
- Minor fixes.
- Added "recursive collections" to View Layer from Collection option. Now all collections inside selected one will be created too.
- Added option to remove selected View Layer in list.
- Added Expand/Collapse properties to Collections list.

---------------

1.0.2

- Added Camera Culling option (Initial state).
- Added Culling Start and End Area Width options.
- Added Culling Area Location options.
- Added Culling Area Scale options.
- Added Culling Mask Z Location (in case of glitches just set this to a higher value).

---------------

1.0.3

- Fixed Camera Culling first state. Camera Culling is now disabled by default. 

---------------

1.0.4

- Fixed minor bugs.
- Added Change View Layers order option. While changing them, every other settings will be hided. 
- Added icon to Collections List.
- Added automation to Smart Geometry Nodes option. Now it will be disabled if it detects any object without Instances On Points node in the root. 

---------------

1.0.5

- Fixed Culling Mask object repeated for each selected object. 
- Fixed new collection sometimes excluded when creating "New View Layer from Collection".

---------------

1.1.0

- Fixed Camera Culling mask location.
- Camera Culling now affects meshes.
- Added option to enable/disable Culling in Meshes.
- Added option to enable/disable Culling in Geometry Nodes.
- Added option to Clean Unused Data.
- Split Options Panel enhanced.

---------------

1.2.0

- Added Cryptomatte passes.
- Added Shader AOVs passes.
- Added Light Groups passes.
- Added Debug and Alpha Threshold to passes.
- Added Filter options to passes.
- Added Override options to passes.
- Added "Expand All Collections" and "Collapse All Collections" to Collections List.
- Added Debug Mode to add-on preferences (in case of bug, enable Debug Mode and start Blender from Console).
- Changed some Interface elements.
- Fixed minor bugs.

---------------

1.3.0

- Added Blender 4.2 compatibility.
- Added compatibility with new Blender Extensions feature. You can install it (local way) into both Extensions or Add-ons.
- Added new 'World Override' feature to Override Options.
- Added "Use only View Layers" feature. Now Split Objects and View Layers features are completely separated from each other. So there is no need to split anything to use View Layers interface.
- Added "Create Composition node" feature. Automatically create a node group with all layers already mixed, allowing to spend your time efficiently. (ex: if it contains all 3 Diffuse passes, it mixes them. If same with Glossy, it mix Diffuse and Glossy, and so on...)
- Changed some Interface elements.
- Fixed bug where selected View Layer changes to first one when collapsing/expanding collections.
- Fixed minor bugs.

---------------

1.4.0

- Added Camera Culling feature to View Layers. In v1.3.0 it was available only with Split Objects.
- "Create Composition node" creates groups for each mixed pass, instead of having a bunch of Mix nodes.
- "Create Composition node" creates a group with all mix nodes, so cleaner.
- "Create Composition node" creates a group with Ambient Occlusion nodes, so even more clean.
- "Create Composition node" creates a group with Denoise nodes.
- Changed Split Settings panel to only show up if selected object has no Geometry Nodes. Because it only affects that kind of objects. 
- Fixed bug where objects with Geometry Nodes doesn't show at all if there were not processed with "Smart Geometry Nodes" option enabled. 
- Fixed Environment pass location order in "Create Composition node". Now it is the first one.
- Fixed Denoise node location order in "Create Composition node". Now it is the last one.

---------------
