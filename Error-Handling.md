# Error Handling

In `v1.1_2`, a custom crash screen was implemented if an exception was reached in a Cobalt callback (meaning, if the error occurred within, for example, `cobalt.draw()`.) These errors are saved to a file in the `.err-logs` directory.

Here is what the screen looks like as of `v1.1_2`:  
![Error example](http://i.imgur.com/XF6j4QK.png)