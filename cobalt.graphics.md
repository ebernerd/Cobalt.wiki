# Graphics
`cobalt.graphics` is a section of Cobalt that acts as a wrapper for a lot of `term` functions that draw to the screen. Some functions are just aliases, while others do new things.

# List of Functions
* `cobalt.graphics.print( text, x, y, colour )` - *prints `text` at `x`,`y`, with the optional `colour`*
* `cobalt.graphics.write( text, x, y, colour )` - *writes `text` at `x`,`y`, with optional `colour`. Does not insert a new line*
* `cobalt.graphics.rect( mode, x, y, w, h, colour )` - *draws a `"filled"` or `"line"` rectangle. This is unlike paintutils because it adds the original `x` and `y` when accounting for `w` and `h`*
* `cobalt.graphics.center( text, y, offset )` - *centers `text` in the middle of the screen at `y`. `offset` is used to push it off the calculated center*
* `cobalt.graphics.centerInArea( text, x1, y1, x2, y2 )` - *centers `text` in area. This centers it vertically and horizontally*
* `cobalt.graphics.pixel( x, y, colour )` - *alias for [paintutils.drawPixel](http://computercraft.info/wiki/Paintutils.drawPixel)*
* `cobalt.graphics.line( x1, y1, x2, y2, colour )` - *alias for [paintutils.drawLine](http://computercraft.info/wiki/Paintutils.drawLine)*
* `cobalt.graphics.setBackgroundColour` - *alias for [term.setBackgroundColour](http://computercraft.info/wiki/Term.setBackgroundColor)*
* `cobalt.graphics.setColour` - *alias for [term.setTextColour](http://computercraft.info/wiki/Term.setTextColor)
* `cobalt.graphics.lighten( colour )` - *returns a lightened shade of `colour`*
* `cobalt.graphics.darken( colour )` - *returns a darkened shade of `colour`*
