# Input Object
The input object is for accepting user text input. They are single line, and as of version 1.0, cannot have the cursor moved from left to right using arrow keys. Multiline inputs (called [Textareas](https://github.com/ebernerd/Cobalt/wiki/Textarea-Object-(Cobalt-UI))) are now available.

This object requires `cobalt.mousepressed( x, y, button )` and `cobalt.mousereleased( x, y, button )`, as well as `cobalt.keypressed( keycode, key )`, `cobalt.keyreleased( keycode, key )`, and `cobalt.textinput( t )` to be defined, with Cobalt UI's callbacks inserted. For cursor flashing, `cobalt.update( dt )` is required as well.

# Attributes
* `x` - the x position, relative to the parent
* `y` - the y position, relative to the parent
* `w` - the width of the object
* `backPassiveColour` - the background colour when the object is not active (taking input)
* `forePassiveColour` - the foreground (text) colour when the object is not active (taking input)
* `backActiveColour` - the background colour when the object is active (taking input)
* `foreActiveColour` - the foreground (text) colour when the object is active (taking input)
* `placeholderColour` - the colour of the placeholder
* `placeholder` - the text that is displayed in the input when no text is inside the input and the object is not active
* `text` - the text inside the input
* `mask` - the character used to mask the text inside the input (i.e., password fields)
* `marginleft` - the left margin, relative to the parent
* `marginright` - the right margin, relative to the parent
* `maxlength` - the maximum string length for the input (defaults to -1, meaning no maximum length)
* `state` - determines if the object should draw, depending on `cobalt.state`. Useful for multi-screen apps. Default is its parent's `state`.

# Methods
* `:resize( w )` - tells the button to resize. Using `Input.w` to resize may cause unexpected results.
* `:setMargins( top, right, bottom, left )` - sets the margins (as of Cobalt v1.0, right and bottom margins do not affect anything)
* `.oncomplete()` - user defined function that fires when the "enter" key is pressed, signaling the submission of the text input

# Example
```lua
local cobalt = dofile( "cobalt" )
cobalt.ui = dofile( "cobalt-ui/init.lua" )

local Panel = cobalt.ui.new({ w = "50%", marginleft="25%", h = "50%", margintop = "25%" })
local Username = Panel:add( "input", {
	w = "80%",
	marginleft="10%",
	y = 4,
	backPassiveColour = colours.lightGrey,
	forePassiveColour = colours.grey,
	backActiveColour = colours.lightGrey,
	placeholder = "Username",
	placeholderColour = colours.grey,
})
local Password = Panel:add( "input", {
	w = "80%",
	marginleft="10%",
	y = 6,
	backPassiveColour = colours.lightGrey,
	forePassiveColour = colours.grey,
	backActiveColour = colours.lightGrey,
	placeholder = "Password",
	placeholderColour = colours.grey,
	mask = "x",
})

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
![result](http://i.imgur.com/w3NdRAI.gif)
