# Build
Information about project build.

## Application

* Builded in Code::Blocks by MinGW 4.6.2..
* For GUI design is used RAD plug-in wxSmith.
* Recomanded add Global variable (Settings->Global variables) **wx -> C:\wxWidgets**.

## wxWidgets framework

* For compilation is necesery [wxWidget 3.0.4](https://github.com/wxWidgets/wxWidgets/archive/v3.0.4.zip)
* MinGW 4.6.2. compilator

### Build commands:

wxWidgets build command requested for Code::Blocks project
Command is necessarily to call from C:\wxWidgets\build\msw\

```
SET PATH=C:\MinGW\bin;C:\MinGW\mingw32\bin
mingw32-make -f makefile.gcc SHARED=0 MONOLITHIC=1 UNICODE=1 BUILD=release
mingw32-make -f makefile.gcc SHARED=0 MONOLITHIC=1 UNICODE=1 BUILD=debug
```