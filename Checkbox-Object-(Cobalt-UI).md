# Checkbox Object
The checkbox object is used to make selections, where only any amount of values are permitted per group. The `group` attribute determines what group the checkbox object is in. By default, checkboxes have the `group` set to `_MAIN`. Any checkbox without the `group` attribute defined will fall under this group.  

This object requires `cobalt.mousepressed( x, y, button )` and `cobalt.mousereleased( x, y, button )` to be defined, with Cobalt UI's callbacks inserted.

# Attributes
* `x` - the x position, relative to the parent
* `y` - the y position, relative to the parent
* `backColour` - the background colour of the object
* `foreColour` - the foreground colour (affects the text colour)
* `char` - the character displayed if the checkbox is selected (defaults to `x`)
* `group` - tells the checkbox what group it is part of
* `label` - tells the checkbox what text to display next to it.
* `val` - tells the checkbox what to return when it is selected (defaults to `self.label`).
* `wrap` - tells the checkbox where to position itself (`left`, `center`)
* `marginleft` - the left margin, relative to the parent
* `marginright` - the right margin, relative to the parent
* `selected` - tells the object if it should be selected or not (used for creating default options)
* `state` - determines if the object should draw, depending on `cobalt.state`. Useful for multi-screen apps. Default is its parent's `state`.

# Methods
* `:setMargins( top, right, bottom, left )` - sets the margins (as of Cobalt v1.0, right and bottom margins do not affect anything)
* `:resize()` - though called internally, this function adjusts the margins and sizes based on the parent's size

# Example
```lua
local cobalt = dofile( "cobalt" )
cobalt.ui = dofile( "cobalt-ui/init.lua" )

local Panel = cobalt.ui.new({ w = "50%", marginleft="25%", h = "50%", margintop = "25%" })
local Checkbox1 = Panel:add( "checkbox", { wrap="center", y=4, label="Option A"})
local Checkbox2 = Panel:add( "checkbox", { wrap="center", y=5, label="Option B"})

function cobalt.draw()
  cobalt.ui.draw()
end

function cobalt.mousepressed( x, y, button )
	cobalt.ui.mousepressed( x, y, button )
end

function cobalt.mousereleased( x, y, button )
	cobalt.ui.mousereleased( x, y, button )
end

cobalt.initLoop()
```
Result:
![result](http://i.imgur.com/JgxkQOy.gif)