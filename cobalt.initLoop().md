# cobalt.initLoop()
The function `cobalt.initLoop()` starts the callback-wrapper for ComputerCraft. Normal ComputerCraft programming is *event based*, meaning you use a function to pull an event, and deal with it's information afterwards. Cobalt is *callback based*, so you write a function that encompasses what you want to do when a specific event happens, while letting other events happen simultaneously.  

`cobalt.initLoop()` should always be called on the last line of a Cobalt project. If it is done anywhere else, the program will crash, not work, or yield unexpected results.