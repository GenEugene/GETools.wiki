## [List of tasks](https://github.com/GenEugene/GETools/milestone/3)

### Locators
* Settings
  * `Hide Parent` - Deactivate visibility on parent locator. Usually better to use with "Sub Locator" checkbox activated.
  * `Sub Locator` - Create an extra locator inside the main locator for additional local control.
  * `Locator Size` - Initial size of new created locators.
* Create
  * `Locator` - Create new locator on the world origin.
  * `Match` - Create and match locators to selected objects.
  * `Parent` - Create and parent constraint locators to selected objects.
* Space Switching
  * `PIN` - Create locators on selected objects and bake animation. After that parent constrain original objects back to locators.
    * `without reverse constraint` - do not constrain original object to created locator.
  * `Pin POS` - the same as "PIN" but only for translations.
  * `Pin ROT` - the same as "PIN" but only for rotations.
  * `Relative` - Create locators on selected objects and bake animation. The last locator becomes the parent of other locators.
    * `skip last object reverse constraint` - ignoring last object constraining.
    * `without reverse constraint` - do not constrain original object to created locator.
  * Aim
    * `-X, +X, -Y, +Y, -Z, +Z` - Bake locators for Aim Space Switching on selected axis and add reverse constraint
      * `without reverse constraint` - bake the same locator but without reverse constraint
    * `Distance` - Locator Aim distance from original object. Need to use non-zero value

### Baking
* `1, 2, 3, 4, <, >` - Baking sample rate, keys will be baked with each N key. Default value is 1. Minimal value is 0.001.
* Classic
  * `Bake Classic` - Regular maya bake "Edit/Keys/Bake Simulation. Use sample rate."
  * `Bake Classic Cut Outer` - Regular maya bake "Edit/Keys/Bake Simulation". Use sample rate. Keys outside of time range or selected range will be removed
* Custom
  * `Bake Custom` - Alternative way to bake. The same if you just set key every frame on time range. Also works with animation layers. Doesn't support Sample Rate.
  * `Bake Custom Cut Outer` - Alternative way to bake. The same if you just set key every frame on time range. Also works with animation layers. Keys outside of time range or selected range will be removed. Doesn't support Sample Rate.
* `Bake Selected By Last Object` - Bake selected objects relative to the last selected object as if they were constrained. Use sample rate.

### Animation
* Delete Keys
  * `Delete Animation` - Delete all animation on selected objects
  * `Delete Key Range` - Delete key range on selected objects
  * `Delete Nonkeyable` - Delete Nonkeyable keys on selected objects
  * `Delete Static` - Delete all static curves on selected
* Curve functions
  * `Euler Filter` - Filter curve by euler filter. Fix some curve issues
* Curve Infinity
  * `Constant` - Set Curve pre/post Infinity to Constant
  * `Linear` - Set Curve pre/post Infinity to Linear
  * `Cycle` - Set Curve pre/post Infinity to Cycle
  * `Offset` - Set Curve pre/post Infinity to Cycle Offset
  * `Oscillate` - Set Curve pre/post Infinity to Oscillate
* Timeline
  * `<<` - Set minimal outer timeline value
  * `<` - Set minimal inner timeline value
  * `>` - Set maximum inner timeline value
  * `>>` - Set maximum outer timeline value
  * `OUTER` - Expand timeline range to outer range
  * `INNER` - Expand timeline range to inner range
  * `FOCUS` - Set timeline inner range on selected range by mouse