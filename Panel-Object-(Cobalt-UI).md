# Panel Object (Cobalt-UI)
In Cobalt-UI, the Panel Object is a container for more objects. This can even include other panels.  
When `cobalt.ui.new()` is called, a new Panel Object is created, and is added to Cobalt-UI's `roots` table. These panels can have children, but are not children. Using `self.parent` calls on roots will not work.

# Attributes
* `x` - the x position of the panel relative to its parent, or screen
* `y` - the y position of the panel relative to its parent, or screen
* `w` - width of the object
* `h` - height of the object
* `backColour` - background colour of the object
* `foreColour` - foreground colour - used when child objects have no `foreColour` set
* `state` - determines during which `cobalt.state` the object can draw.
* `alwaysfocus` - determines if the panel should always be on the top of the drawing order
* `marginleft` - determines how far from the `x` value the object should be
* `margintop` - determines how far from the `y` value the object should be
* `wrap` - alignment settings. Possible values are `left` (default), `center`, and `right`
* `state` - determines if the object should draw, depending on `cobalt.state`. Useful for multi-screen apps. If the Panel is a root, it's default is `_ALL`, meaning it will draw in any state. If the Panel is a child, it's default is its parent's `state`.

# Methods
* `:add( type, data )` - adds a new child object to the panel. `type` must be a string containing the child object type (e.g., `"text"` or `"input"`). `data` is a table containing all data that controls the child object
* `:bringToFront()` - sends identified panel to the front of the draw order of containing object (either `cui.roots` or object's parent's children table), *This function is called internally and should not need to be called manually*
* `:sendToBack()` - sends identified panel to the back of the draw order of containing object (either `cui.roots` or object's parent's children table)  *This function is called internally and should not need to be called manually*
* `:resize( w, h )` - tells the panel to resize. Using `Panel.w` or `Panel.h` to resize may cause unexpected results.
* `:setMargins( top, right, bottom, left )` - sets the margins (as of Cobalt v1.0, right and bottom margins do not affect anything)
* `:getCheckResults( group )` - returns a table of all the checkbox results in `group`. Pass `_ALL` as the group argument if you want all checked checkboxes in the panel
* `:getRadioResults( group )` - returns a table of all the radio results in `group`. Pass `_ALL` as the group argument if you want all checked radios in the panel

# Example
```lua
local cobalt = dofile( "cobalt" )
cobalt.ui = dofile( "cobalt-ui/init.lua" )

local Panel = cobalt.ui.new({ w = "50%", marginleft="25%", h = "50%", margintop = "25%" })
local Panel2 = Panel:add( "panel",{ w = "50%", marginleft="25%", h = "60%", margintop = "25%", backColour = colours.blue })

function cobalt.draw()
  cobalt.ui.draw()
end

cobalt.initLoop()
```
Result:
![result](http://i.imgur.com/ckglA60.png)