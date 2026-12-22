# Custom Sportswear Store

[繁體中文](README.md)

A Windows desktop shopping app written in C++17 and wxWidgets. It has 14 products in 12 colorways. You can print your name on them, and jerseys also take a number and a team name. The interface switches between Chinese and English.

<p align="center"><img src="docs/screenshots/turntable.gif" width="640" alt="Dragging a product image to rotate it 360 degrees"></p>

## Features

- Product search, categories and saved items
- 360 degree preview that updates as you change color, size and printed text
- Jerseys, team orders and size advice
- Cart, coupon codes, free shipping over NT$2,000
- Shipping details, order history, and receipts saved as images

This is a demo. Nothing is charged or shipped.

## Screens

<p align="center">
  <img src="docs/screenshots/02-products.png" width="420" alt="All products">
  <img src="docs/screenshots/03-jersey.png" width="420" alt="Custom jersey">
</p>
<p align="center">
  <img src="docs/screenshots/06-cart.png" width="420" alt="Cart">
  <img src="docs/screenshots/09-orders.png" width="420" alt="My orders">
</p>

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
