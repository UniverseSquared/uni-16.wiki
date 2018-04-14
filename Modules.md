# Modules

Modules in UNI-16 are APIs for interfacing with peripherals such as the GPU.

## GPU

The GPU module handles rendering onto the screen.

`gpu.print(text, x, y, [sx = 1], [sy = 1])`

`gpu.printf(text, x, y, limit, [align = "left"])`

`gpu.rectangle(x, y, w, h, [fill = true])`

`gpu.circle(x, y, radius, [fill = true])`

`gpu.ellipse(x, y, xradius, yradius, [fill = true])`

`gpu.setColor(red, green, blue, alpha)`

`gpu.getColor()`

`gpu.getSize()`

`gpu.setFont(font)`

`gpu.getFont()`

## CPU

The CPU module handles simple commands for the system.

`cpu.shutdown()`

`cpu.time()`

## FS

The FS module handles writing to and reading from the filesystem.

`fs.read(path, size)`

`fs.write(path, data, size)`

`fs.load(path)`

`fs.getItems(path, extension)`

`fs.exists(path)`

`fs.getInfo(path)`

## Keyboard

The Keyboard module handles interacting with the user's keyboard.

`keyboard.isDown(id)`

## Math

The Math module provides various math functions.

`math.random(min, max)`

`math.seed(seed)`

`math.floor(num)`

`math.sin(num)`

`math.cos(num)`

`math.tan(num)`