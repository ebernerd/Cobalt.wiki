# Panel Object (Cobalt-UI)
In Cobalt-UI, the Panel Object is a container for more objects. This can even include other panels.  
When `cobalt.ui.new()` is called, a new Panel Object is created, and is added to Cobalt-UI's `roots` table. These panels can have children, but are not children. Using `self.parent` calls on roots will not work.

# Attributes
* `x` - *the x position of the panel relative to its parent, or screen*
* `y` - *the y position of the panel relative to its parent, or screen*
* `w` - *width of the object*
* `h` - *height of the object*
* `backColour` - *background colour of the object*
* `foreColour` - *foreground colour - used when child objects have no `foreColour` set*
* `state` - *determines during which `cobalt.state` the object can draw.*
* `alwaysfocus` - *determines if the panel should always be on the top of the drawing order*
* `marginleft` - *determines how far from the `x` value the object should be*
* `marginright` - *pretty useless right now*
* `margintop` - *determines how far from the `y` value the object should be*
* `marginbottom` - *pretty useless right now*
* `wrap` - *alignment settings. Possible values are `left` (default), `center`, and `right`*

# Methods
* `:add( type, data )` - *adds a new child object to the panel. `type` must be a string containing the child object type (e.g., `"text"` or `"input"`). `data` is a table containing all data that controls the child object*
* `:bringToFront()` - *sends identified panel to the front of the draw order of containing object (either `cui.roots` or object's parent's children table)*
* `:sendToBack()` - *sends identified panel to the back of the draw order of containing object (either `cui.roots` or object's parent's children table)*

# Example
```lua
local cobalt = dofile( "cobalt" )
cobalt.ui = dofile( "cobalt-ui/init.lua" )

Panel1 = cobalt.ui.new( { w = 30, h = 15, backColour = colours.white } )
Panel2 = Panel1:add( "panel", { backColour = colours.blue } )
Panel2:centerInParent( true, true ) --NOW DEPRECIATED--
function cobalt.draw() 
    cobalt.ui.draw()
end

cobalt.initLoop()
```
Result:
![result](http://i.imgur.com/235Z4SD.png)
####Note: *this was programmed when `:centerInParent()` was still supported. An updated example will be provided soon.