# Custom Sportswear Store

[繁體中文](README.md)

A little sports shop on your desktop. 14 products in 12 colors: spin them around, print your name on them, and add a number and team name to a jersey.

<p align="center"><img src="docs/screenshots/turntable.gif" width="640" alt="360"></p>

<p align="center">
  <img src="docs/screenshots/02-products.png" width="49%" alt="products">
  <img src="docs/screenshots/03-jersey.png" width="49%" alt="jersey">
</p>
<p align="center">
  <img src="docs/screenshots/06-cart.png" width="49%" alt="cart">
  <img src="docs/screenshots/09-orders.png" width="49%" alt="orders">
</p>

## Try it

Windows 10 or 11.

1. [Download the Windows build](../../releases/latest) (a zip file).
2. Right-click it and choose Extract All.
3. Double-click `CustomSportswearStore.exe`. If Windows shows a blue warning, choose More info, then Run anyway.

The button at the top right switches between Chinese and English. Checkout is a demo; nothing is charged or shipped.

## Build it

Written in C++17 with wxWidgets 3.3 and Visual Studio 2026. Point the `WXWIN` environment variable at a wxWidgets x64 static build, open `CustomSportswearStore.sln` and press F5.
