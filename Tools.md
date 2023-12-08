## [List of tasks](https://github.com/GenEugene/GETools/milestone/3)

### Locators
* `Hide Parent` - Deactivate visibility on parent locator. Usually better to use with "Sub Locator" checkbox activated
* `Sub Locator` - Create an extra locator inside the main locator for additional local control
* `Locator Size` - Initial size of locator
* `Locator` - Create new locator on the world origin
* `Locators Match` - Create and match locators to selected objects
* `Locators Parent` - Create and parent constraint locators to selected objects
* `Locators Bake` - Create locators on selected objects and bake animation
* `Locators Bake + Reverse` - Create locators on selected objects and bake animation. After that parent constrain original objects back to locators
* `Locators Relative` - Create locators on selected objects and bake animation. The last locator becomes the parent of other locators
* `Locators Relative + Reverse` - Create locators on selected objects and bake animation. The last locator becomes the parent of other locators.
  * `Skip last object constraint` - Right click allows you to bake the same operation but with constrained last object.
* `-X` - Bake locators for Aim Space Switching on -X axis and add reverse constraint
* `+X` - Bake locators for Aim Space Switching on +X axis and add reverse constraint
* `-Y` - Bake locators for Aim Space Switching on -Y axis and add reverse constraint
* `+Y` - Bake locators for Aim Space Switching on +Y axis and add reverse constraint
* `-Z` - Bake locators for Aim Space Switching on -Z axis and add reverse constraint
* `+Z` - Bake locators for Aim Space Switching on +Z axis and add reverse constraint
  * `without reverse constraint` - bake the same locator but without reverse constraint
* `Distance` - Locator Aim distance from original object. Need to use non-zero value

### Baking
* `Bake Classic` - Regular maya bake "Edit/Keys/Bake Simulation"
* `Bake Classic Cut Outer` - Regular maya bake "Edit/Keys/Bake Simulation". Keys outside of time range or selected range will be removed
* `Bake Custom` - Alternative way to bake. The same if you just set key every frame on time range. Also works with animation layers
* `Bake Custom Cut Outer` - Alternative way to bake. The same if you just set key every frame on time range. Also works with animation layers. Keys outside of time range or selected range will be removed
* `Bake Selected By Last Object` - Bake selected objects relative to the last selected object as if they were constrained

### Animation
* `Delete Animation` - Delete all animation on selected objects
* `Delete Key Range` - Delete key range on selected objects
* `Delete Nonkeyable` - Delete Nonkeyable keys on selected objects
* `Delete Static` - Delete all static curves on selected
* `Euler Filter` - Filter curve by euler filter. Fix some curve issues
* `Constant` - Set Curve pre/post Infinity to Constant
* `Linear` - Set Curve pre/post Infinity to Linear
* `Cycle` - Set Curve pre/post Infinity to Cycle
* `Offset` - Set Curve pre/post Infinity to Cycle Offset
* `Oscillate` - Set Curve pre/post Infinity to Oscillate
* `<<` - Set minimal outer timeline value
* `<` - Set minimal inner timeline value
* `>` - Set maximum inner timeline value
* `>>` - Set maximum outer timeline value
* `OUTER` - Expand timeline range to outer range
* `INNER` - Expand timeline range to inner range
* `FOCUS` - Set timeline inner range on selected range by mouse