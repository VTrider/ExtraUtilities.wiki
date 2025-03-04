# Welcome to the Extra Utilities wiki!

## Index
* [Function Documentation](https://github.com/VTrider/ExtraUtilities/wiki/Functions)
* [Callback Documentation](https://github.com/VTrider/ExtraUtilities/wiki/Callbacks)
* [Keycodes](https://github.com/VTrider/ExtraUtilities/wiki/GetGameKey()-Keycodes)
* [Structs](https://github.com/VTrider/ExtraUtilities/wiki/Structs)
* [Enums](https://github.com/VTrider/ExtraUtilities/wiki/Enums)

## How to use

The .dll file is used as a standard lua module, simply call require() in your script after setting your package.cpath and assign the library to a local variable to access the provided functions. All that's required is some familiarity with lua and the bz standard library. Check out some [examples](https://github.com/VTrider/ExtraUtilities/tree/main/examples) for inspiration!

## Performance

Fast as fk! Most functions have been profiled and have less than 0.5μs of runtime. You should have enough headroom for 500-1000 calls per frame with the most intensive functions (returning vectors/tables/matrices).