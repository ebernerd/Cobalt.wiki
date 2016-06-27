# Cobalt-UI
---
Cobalt-UI (internally referred to as "cui") is a UI lib written for Cobalt that allows you to easily make UI-based programs using Cobalt's callback system.

# Installation
---
To install Cobalt-UI, you must first get the `cobalt-ui` folder and place it in your ComputerCraft project. Then, write these lines of code:

```lua
cobalt = dofile( "cobalt" ) --require cobalt's main lib
cobalt.ui = dofile( "cobalt-ui/init.lua" ) --initialize cobalt-ui
```
*Note: you do not have to refer to it as cobalt.ui. For the sake of continuity, all Cobalt-UI functions written in the wiki have the library loaded as `cobalt.ui`*