# Creating a Custom OS

It is possible to create a custom OS in UNI-16 if you don't like sOS.

You can remove sOS and create your own OS for UNI-16 by deleting `os/sos` in the game's folder and create a new folder, e.g. `os/myos`. The name of the folder is known as the OS's id (e.g. `myos`).

To make the OS bootable, create a file in the its folder called `init.lua` with the contents
```lua
local OS = {}

function OS.load()
end

return OS
```
This is a basic OS that will not do anything. Note that OS.load is not required. The `OS` table can be named anything, and it will be passed to the BIOS so that your events can be handled correctly. You can use all the default events from Love2D, for example, `draw`:
```lua
local OS = {}

function OS.draw()
    gpu.print("Hello, world!", 5, 5)
end

return OS
```
This would show the text `Hello, world!` at the coordinates `5, 5`.

As you will notice, OS's are not written with the same APIs as game carts, they are written using Module APIs. You can see further information about this [here](https://github.com/UniverseSquared/uni-16/wiki/Modules).

To boot your custom OS, while the BIOS screen is visible, press F2 and then the number next to your OS's name. To make the BIOS load your OS by default, edit the file `bios/default` with the id of your OS. Note: in `bios/default`, make sure that *only* your OS id is in the file. Make sure your editor doesn't place a newline at the end of the file, or else it will not work.