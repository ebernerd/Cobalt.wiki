# Graphics
`cobalt.graphics` is a section of Cobalt that acts as a wrapper for a lot of `term` functions that draw to the screen.
As of version `1.1_0`, `cobalt.graphics` is wrapped for Surface, so drawing no longer has flickering.

# List of Functions
* `cobalt.graphics.print( text, x, y, colour, backColour )` - prints `text` at `x`,`y`, with the optional `colour` and `backColour`
* `cobalt.graphics.write( text, x, y, colour )` - writes `text` at `x`,`y`, with optional `colour`. Does not insert a new line
* `cobalt.graphics.rect( mode, x, y, w, h, colour )` - draws a `"filled"` or `"line"` rectangle. This is unlike paintutils because it adds the original `x` and `y` when accounting for `w` and `h`
* `cobalt.graphics.center( text, y, offset, lim, backColour, colour )` - centers `text` in the middle of the screen at `y`, with the optional `colour` and `backColour`. `offset` is used to push it off the calculated center, and `lim` is how wide the text can get (default is `cobalt.window.getWidth()`)
* `cobalt.graphics.pixel( x, y, colour )` - draws a pixel at `x` and `y`
* `cobalt.graphics.line( x1, y1, x2, y2, colour )` - draws a line, starting at (`x1`,`y1`) and ends at (`x1`,`y2`)
* `cobalt.graphics.lighten( colour )` - returns a lightened shade of `colour`
* `cobalt.graphics.darken( colour )` - returns a darkened shade of `colour`

## Depreciated Functions
* `cobalt.graphics.centerInArea( text, x1, y1, x2, y2 )` - centers `text` in area. This centers it vertically and horizontally (*depreciated in `1.1_0`*)
* `cobalt.graphics.setBackgroundColour` - alias for [term.setBackgroundColour](http://computercraft.info/wiki/Term.setBackgroundColor)
* `cobalt.graphics.setColour` - alias for [term.setTextColour](http://computercraft.info/wiki/Term.setTextColor)
