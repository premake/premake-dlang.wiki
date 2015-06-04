Additional build flags available to D language projects.

See premake [flags](https://github.com/premake/premake-core/wiki/flags) for usage.

### Parameters ###

| Flag                  | Description                                                                           |
|-----------------------|---------------------------------------------------------------------------------------|
| CodeCoverage          | Generate code to perform code coverage analysis. [doc](http://dlang.org/dmd-windows.html#switch-cov) |
| Deprecated            | Allow deprecated features. [doc](http://dlang.org/dmd-windows.html#switch-d)          |
| Documentation         | Generate documentation from source. [doc](http://dlang.org/dmd-windows.html#switch-D) |
| GenerateHeader        | Generate D interface (.di) file. [doc](http://dlang.org/dmd-windows.html#switch-H)    |
| GenerateJSON          | Generate JSON file. [doc](http://dlang.org/dmd-windows.html#switch-X)                 |
| GenerateMap           | Generate a .map file [doc](http://dlang.org/dmd-windows.html#switch-map)              |
| NoBoundsCheck         | Disable array bounds checking. [doc](http://dlang.org/dmd-windows.html#switch-boundscheck) |
| Profile               | Generate code to profile runtime performance. [doc](http://dlang.org/dmd-windows.html#switch-profile) |
| Quiet                 | Suppress non-essential compiler messages. [doc](http://dlang.org/dmd-windows.html#switch-quiet) |
| RetainPaths           | Retain paths in debug information. [doc](http://dlang.org/dmd-windows.html#switch-op) |
| SeparateCompilation   | Compile modules individually into separate object files.                              |
| SymbolsLikeC          | Debug info should pretend to be C. [doc](http://dlang.org/dmd-windows.html#switch-gc) |
| UnitTest              | Generate code to run unit tests. [doc](http://dlang.org/dmd-windows.html#switch-unittest) |
| Verbose               | Verbose compiler output. [doc](http://dlang.org/dmd-windows.html#switch-v)            |


### Applies To ###

Project and file configurations, though not all flags are yet supported for files across all exporters.
