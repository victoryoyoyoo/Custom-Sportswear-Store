# 運動用品客製購物系統

[English](README.en.md)

用 C++17 和 wxWidgets 寫的 Windows 桌面購物程式。14 款商品、12 種配色，可以印上自己的名字，球衣還能印姓名、背號和隊名。介面可切換中文和英文。

<p align="center"><img src="docs/screenshots/turntable.gif" width="640" alt="拖曳商品圖旋轉 360 度"></p>

## 功能

- 商品搜尋、分類和收藏
- 360 度旋轉預覽，改顏色、尺寸和印字時畫面即時更新
- 球衣和團體訂購、尺寸建議
- 購物車、優惠碼、滿 NT$2,000 免運
- 填寫收件資料、查看訂單、把收據存成圖片

這是示範程式，不會真的收款或出貨。

## 畫面

<p align="center">
  <img src="docs/screenshots/02-products.png" width="49%" alt="全部商品">
  <img src="docs/screenshots/03-jersey.png" width="49%" alt="客製球衣">
</p>
<p align="center">
  <img src="docs/screenshots/06-cart.png" width="49%" alt="購物車">
  <img src="docs/screenshots/09-orders.png" width="49%" alt="我的訂單">
</p>

## 怎麼跑

[下載 Windows 版](../../releases/latest)，解壓縮後執行。

## 自己編

需要 Visual Studio 2026（C++ 桌面開發，PlatformToolset v145）和 wxWidgets 3.3。

1. 把 wxWidgets 編成 x64 靜態函式庫，輸出在 `lib\vc_x64_lib`。
2. 設定環境變數 `WXWIN` 指到 wxWidgets 資料夾，或在 `CustomSportswearStore` 資料夾放一個 `wx.local.props`（不會進 git）：

```xml
<Project>
  <PropertyGroup>
    <WXWIN>C:\wxWidgets-3.3.0</WXWIN>
  </PropertyGroup>
</Project>
```

3. 打開 `CustomSportswearStore.sln`，選 x64 按 F5。
