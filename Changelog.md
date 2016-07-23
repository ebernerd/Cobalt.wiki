# Changelog

## Cobalt `1.1_0`
## Cobalt Core

### Additions
+ `cobalt.graphics` ported to CrazedProgrammer's Surface API to eliminate screen flickering on any device
+ `cobalt.mouse`
	+ `.isDown(button)` - returns `true` if `button` is down

### Modifications
+ `cobalt.graphics.center` now wraps text to the edge of the screen or the limit passed to the function.
+ `cobalt.graphics` is ported to Surface (the Cobalt "surface" is `cobalt.application.view`)
+ `cobalt.keyboard.isDown(key)` will check if `key` is passed as an argument. If not, returns true or false if *any* key is down.

### Removals
+ `cobalt.graphics.centerInArea()`
+ `cobalt.graphics.setColour`
+ `cobalt.graphics.setBackgroundColour`

### Bug Fixes
+ Lots and lots of rounding issues

## Cobalt UI

### Additions
+ `textareas` - multiline inputs
+ Input objects now have a full sized cursor, and can be navigated via the arrow keys

### Modifications
+ `:setMargins` - syntax changed from `:setMargins( top, right, bottom, left )` to `:setMargins( top, left )`

### Removals
+ Bottom and right margins

### Bug fixes
+ Fixed percentage issues
	+ using percentages with single digits (like `5%` or `05%`), as well as `100%` would return incorrect values.
+ Percentages for `x` and `y` now work properly
+ Many other small bugfixes

---

## Cobalt `1.0`
+ Initial release