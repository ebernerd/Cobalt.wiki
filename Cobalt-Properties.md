# Cobalt Properties
Cobalt has a few properties that are worth knowing, as they can change how your project runs.  

* `cobalt.updatespeed` - *a number that tells the callback wrapper how often to run the `cobalt.update( dt )` and subsequent `cobalt.draw()` functions*.
* `cobalt.raw` - *tells Cobalt whether to use `os.pullEvent()` or `os.pullEventRaw()`. Raw event pulls cannot be terminated using Ctrl+T, so the default is set to `false`*.
* `cobalt.state` - *a basic state manager. Necessity for [Cobalt-UI](https://github.com/ebernerd/Cobalt/wiki/Cobalt-UI)*.
* `cobalt.version` - *a control to write Cobalt version-specific programs or functions*.