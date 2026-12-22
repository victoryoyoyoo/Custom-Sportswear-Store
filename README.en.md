# Custom Sportswear Store

[繁體中文](README.md)

A Windows shopping app written in C++17 and wxWidgets. It has 14 products, each of which can carry your name; jerseys can also print a name and number.

<p align="center"><img src="docs/screenshots/turntable.gif" width="640" alt="Dragging a product image to rotate it 360 degrees"></p>

## Run

[Download the Windows build](../../releases/latest), unzip and run.

## Build

Requires Visual Studio 2026 (Desktop development with C++, PlatformToolset v145) and wxWidgets 3.3.

1. Build wxWidgets as x64 static libraries into `lib\vc_x64_lib`.
2. Set the `WXWIN` environment variable to the wxWidgets folder, or put a `wx.local.props` in the `CustomSportswearStore` folder (ignored by git):

```xml
<Project>
  <PropertyGroup>
    <WXWIN>C:\wxWidgets-3.3.0</WXWIN>
  </PropertyGroup>
</Project>
```

3. Open `CustomSportswearStore.sln`, choose x64 and press F5.
