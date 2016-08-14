# Textarea Object
*not to be confused with [Inputs](https://github.com/ebernerd/Cobalt/wiki/Input-Object-(Cobalt-UI))*

The textarea object is for accepting user text input. They are multiline, accept mouse clicking, and scroll vertically and horizontally.

This object requires `cobalt.mousepressed( x, y, button )` and `cobalt.mousereleased( x, y, button )`, as well as `cobalt.keypressed( keycode, key )`, `cobalt.keyreleased( keycode, key )`, and `cobalt.textinput( t )` to be defined, with Cobalt UI's callbacks inserted. For cursor flashing, `cobalt.update( dt )` is required as well.

# Attributes
* `x` - the x position, relative to the parent
* `y` - the y position, relative to the parent
* `w` - the width of the object
* `h` - the height of your obejct
* `backPassiveColour` - the background colour when the object is not active (taking input)
* `forePassiveColour` - the foreground (text) colour when the object is not active (taking input)
* `backActiveColour` - the background colour when the object is active (taking input)
* `foreActiveColour` - the foreground (text) colour when the object is active (taking input)
* `marginleft` - the left margin, relative to the parent
* `marginright` - the right margin, relative to the parent
* `maxlength` - the maximum string length for each line of the textinput (defaults to `-1`, so no max)
* `state` - determines if the object should draw, depending on `cobalt.state`. Useful for multi-screen apps. Default is its parent's `state`.

# Methods
* `:resize( w )` - tells the button to resize. Using `Input.w` to resize may cause unexpected results.
* `:setMargins( top, right, bottom, left )` - sets the margins (as of Cobalt v1.0, right and bottom margins do not affect anything)
* `:setText( line, text )` - sets `line` to `text`.
* `:appendText( line, text)` - adds `text` to the end of `line`
* `:getText( format )` - returns the textarea's text in a format. Default is `string` (which can also be passed as `str` or `s`), where it concatenates all of the lines with `\n` characters. `table` (which can also be passed as `tbl` or `t`) returns a table.

# Example
```lua
local cobalt = dofile( "cobalt" )
cobalt.ui = dofile( "cobalt-ui/init.lua" )

local Panel = cobalt.ui.new( {backColour = colours.blue, w="100%", h="100%"} )
local Textarea = Panel:add( "textarea", {

  w="50%",
  h="50%",
  x="25%",
  y="25%"

} )

function cobalt.draw()
  cobalt.ui.draw()
end

function cobalt.update( dt )
  cobalt.ui.update( dt )
end

function cobalt.mousepressed( x, y, button )
  cobalt.ui.mousepressed( x, y, button )
end

function cobalt.mousereleased( x, y, button )
  cobalt.ui.mousereleased( x, y, button )
end

function cobalt.keypressed( keycode, key )
  cobalt.ui.keypressed( keycode, key )
end

function cobalt.keyreleased( keycode, key )
  cobalt.ui.keyreleased( keycode, key )
end

function cobalt.textinput( t )
  cobalt.ui.textinput( t )
end

cobalt.initLoop()
```
Result:  
![result](http://i.imgur.com/2KPZ1CR.gif)
