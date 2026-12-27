# 批次自動調色

https://z88487561.github.io/auto-tone/

在瀏覽器中分析、調整並批次匯出照片的免安裝工具。照片只在本機瀏覽器處理，不會上傳到伺服器。

## 功能

- 一次載入多張照片，依瀏覽器支援度接受 JPG、PNG、WebP、HEIC 等格式。
- 自動分析照片並提供曝光、對比、亮部、陰影、白色、黑色、鮮豔度及飽和度調整。
- 可預覽調整結果、比較原圖，並微調單張照片。
- 匯出 JPEG、WebP 或 PNG；可設定品質，並以下拉選單選擇輸出尺寸（原尺寸或長邊 4096 / 2560 / 2048 / 1920…px，或自訂；維持原始比例、不會放大）。
- 可勾選「移除 EXIF、GPS 位置與其他中介資料」（預設勾選）。取消勾選時，會把原圖的 EXIF、XMP、IPTC 寫回輸出檔（Orientation 已重設、像素尺寸已更新、舊縮圖已移除；ICC 色彩描述檔不保留，HEIC 來源無法讀取中介資料）。
- 批次處理多張照片時下載 ZIP。
- 支援安裝為 PWA；首次連線載入後可離線開啟應用程式。

## 使用方式

1. 在支援現代 JavaScript 與 Canvas API 的瀏覽器開啟網站。
2. 點選上傳區或拖曳照片進入。
3. 調整自動強度、單張參數與輸出設定。
4. 按「處理全部並下載」或「只下載這張」。

選取照片及輸出皆在瀏覽器本機完成；請使用可信任的裝置處理私人照片。

## 專案檔案

| 檔案 | 用途 |
| --- | --- |
| `index.html` | 應用程式、介面與影像處理程式 |
| `manifest.webmanifest` | PWA 名稱、啟動方式及圖示設定 |
| `sw.js` | 離線快取與 Service Worker |
| `icon.svg`、`icons/` | 網站及安裝圖示 |

本專案沒有外部執行期相依套件。

## AI 模型

`model.bin` 轉自 [Image-Adaptive-3DLUT](https://github.com/HuiZeng/Image-Adaptive-3DLUT)（Zeng 等，Apache-2.0）的 sRGB 預訓練權重（轉為半精度），訓練資料為 MIT-Adobe FiveK。授權全文見 `LICENSE-3DLUT`。
