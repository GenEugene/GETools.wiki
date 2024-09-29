## [List of tasks](https://github.com/GenEugene/GETools/milestone/1)

# FEATURES
* Works fast with all selected objects in order
* nParticle based (full particle settings control)
* Translate bake
* Rotate bake (don't forget to use offset sliders)
* Baking on override layers
* Hierarchy mode
* Loop mode

***

# MENU
* `Edit`
  * `Reset Settings` - Reset all setting in Overlappy.
* `Options`
* `Use Hierarchy` - Bake simulation for all child hierarchy of selected objects.
* `Bake To Override Layer` - Bake animation into override layers. If turned off animation will be baked directly to selected objects.
* `Loop` - Use for cycles. Important to have cycle constant animation curves.
* `Delete Setup After Bake` - Remove particle setup after baking end.
* `Pre Loop Cycles 0, 1, 2, 3, 4` - how many loops will be simulated before current time range. Less is faster, more is longer.
* `Select`
  * `Nucleus` - Select nucleus objects if exists.
  * `Particles` - Select particles objects if exists.

# LAYERS
* `Delete "BaseAnimation" Layer` - All animation layers will be deleted.
* `Delete Temp Layer` - Only Temp layer and child layers will be deleted.
* `Move To Safe Layer` - Move Temp layer sublayers to Safe layer.
* `Delete Safe Layer` - Only Safe layer and child layers will be deleted.
* `Move To Temp Layer` - Move Safe layer sublayers to Temp layer.

# NUCLEUS PROPERTIES
* `Time Scale` - Nucleus Time Scale.

# PARTICLE SIMULATION
### SETUP AND BAKE
* `SETUP` - Create particle rig for first selected object. Use this step for setup settings. Setup runs every time for each selected object.
* `DELETE` - Delete particle rig if exists.
* `TRANSLATION` - Bake simulation for translation attributes.
  * `translate with offset` - Bake simulation for translation attributes with offset.
* `ROTATION` - Bake simulation for rotation attributes.
* `COMBO` - Bake translation and rotation in order.
  * `rotate + translate` - Bake rotation and translation in order.

### AIM OFFSET
* `Mirror X, Y, Z` - Mirror particle offset value to opposite.
* `Move X, Y, Z` - Move particle from original object. Important to use offset for Rotation baking.

### DYNAMIC PROPERTIES
* `Radius` - Particle Radius.
* `G.Smooth` - Particle Goal Smooth.
* `G.Weight` - Particle Goal Weight.
* `Conserve` - Particle Conserve.
* `Drag` - Particle Drag.
* `Damp` - Particle Damp.

***

# USEFUL LINKS
* https://vimeo.com/196234485
* https://www.youtube.com/watch?v=BTBZgLYO6eo&feature=youtu.be&t=490
* https://around-the-corner.typepad.com/adn/2019/04/cached-playback-issues-and-their-workarounds.html

***

# USE SCENARIO
- Setup
  - This is unnecessarily step, it give you an idea how simulation looks like. It's a simple way to test simulation before baking.
  - Press Delete to remove all temporary setup, you don't need to keep this setup in your scene, it will be created each time for simulation needs.
- Translation
  - Select objects you want.
  - Press Translation button to start baking simulation.
  - Objects will we baked one by one in the order of selection.
- Rotation
  - It's important to tweak offsets first and don't use 0 values.
    - Press Setup button to see particle sample. Tweak radius if it too small or big.
    - Go to Particle Offset section and move sliders axis you need.
    - Use mirror checkboxes to flip values if needed.
    - Particle should have distance from original object, if there are no distance, rotation will not be baked.
  - After offset tweaks you can bake Rotations as Translations, just select all objects in order and press Rotation button.
- Combo
  - Simple idea - use Translation + Rotation for each object
  - You can do it manually if you bake Translation and Rotation in order.
  - The reason why this separate button exists, if I need to bake Translation + Rotation for bunch of selected objects, it's just easier to bake many objects.
- Options
  - Hierarchy
    - Automatically bake simulation for all children.
    - Do not recommended to use it by default.
  - Layer
    - Allows to bake simulation to override animation layer.
    - Deactivated layer checkbox will cause baking simulation directly to selected objects to BaseAnimation layer.
  - Loop
    - Best option for cycles.
    - Current version only works with cycled animation, be sure that you use cycle infinity on your curves.
  - Clean
    - Need for cleaning rig after simulation done.
    - Rig deleted after each simulation done, in uncheck this option then after baking you will see particle setup and you need manually delete it by Delete button or select on Outlined and delete as regular objects.
- Particle Attributes
  - Radius affects only visual size of particle. Adjust it if particle is too small or big.
  - All other attributes taken from particle simulation settings, nucleus and particle goal node.
    - Start from using default values and then try to change G.Weight, Time Scale and G.Smooth.
    - If you need more control, try to change Damp and Drag.
    - In the end you can try to use Conserve attribute if you like this effect.