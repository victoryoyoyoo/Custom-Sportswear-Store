# 運動用品客製購物系統

[English](README.en.md)

在自己的電腦上逛一間運動用品店。14 款商品、12 種配色，轉一圈看看，印上自己的名字，球衣還能加背號和隊名。

<p align="center"><img src="docs/screenshots/turntable.gif" width="640" alt="360"></p>

<p align="center">
  <img src="docs/screenshots/02-products.png" width="49%" alt="products">
  <img src="docs/screenshots/03-jersey.png" width="49%" alt="jersey">
</p>
<p align="center">
  <img src="docs/screenshots/06-cart.png" width="49%" alt="cart">
  <img src="docs/screenshots/09-orders.png" width="49%" alt="orders">
</p>

## 打開來玩

Windows 10 或 11。

1. [下載 Windows 版](../../releases/latest)（zip 檔）。
2. 右鍵「全部解壓縮」。
3. 雙擊 `CustomSportswearStore.exe`。跳出藍色警告的話，按「其他資訊」再按「仍要執行」。

右上角可以切換中文和英文。結帳只是示範，不會收款或出貨。

## 自己編

用 C++17 和 wxWidgets 3.3 寫的，需要 Visual Studio 2026。把 `WXWIN` 環境變數指到編好的 wxWidgets（x64 靜態函式庫），打開 `CustomSportswearStore.sln` 按 F5。
