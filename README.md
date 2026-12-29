# MicroBIM

A console program that designs a simple house: you enter the dimensions of the house, a door and windows, pick materials, and it draws the result as ASCII art and totals the price.

![img](https://i.ibb.co/nQqcsKg/Demo.png)

## Status

Small finished exercise from late 2021.

## Stack

C++, CMake 3.13 or later. No external libraries.

## Build

Not verified.

```bash
cmake -S . -B build
cmake --build build
./build/HouseBuilder/HouseBuilder
```

With multi-config generators such as Visual Studio the executable is in a `Debug` or `Release` subfolder.

## Layout

- `ConsoleDrawer/` - library that draws lines, boxes and circles on a character canvas
- `HouseBuilder/` - the program: builder, house, door, window, input and output

## License

MIT, see [LICENSE](LICENSE).
