# PDF Tool

離線 PDF 閱讀與編輯工具，Windows 桌面版。所有檔案都在本機處理，不上傳、不追蹤、無廣告。

目前版本：v0.4.1

## 功能

- 開啟本機 PDF、拖放開啟、範例文件
- 縮圖、書籤、頁面跳轉、連續捲動、縮放、旋轉
- 全文搜尋、文字選取
- 螢光筆、便利貼、打字機、自由繪圖、線條、箭頭、矩形、圓形、圖章
- 頁面刪除、複製、旋轉、排序、插入空白頁
- 合併 PDF、插入其他 PDF、擷取頁面、分割 PDF
- 書籤新增、編輯、刪除與階層
- AcroForm 表單填寫與儲存
- 手寫／圖片簽名、插入圖片
- 圖片偵測、刪除、移動、縮放；框選擷取移動（圖片與整頁黏合時）
- 扁平化註解與表單
- 匯出頁面圖片、文字與區域截圖

## 隱私與資安

- 完全離線運作，PDF 不會上傳到任何伺服器
- 無追蹤、無分析、無廣告、無第三方網路請求
- PDF 內嵌 JavaScript 與 XFA 已停用
- 檔案大小、頁數與註解數量設有上限，避免惡意或異常 PDF 耗盡資源
- Windows 建置由 GitHub Actions 執行，Actions 以 commit SHA 固定，
  建置工具以 lockfile 鎖定版本與完整性雜湊

## 第三方元件

- PDF.js 6.5.438（Mozilla，Apache License 2.0）
- @cantoo/pdf-lib 2.11.1（MIT License，pdf-lib 的維護中分支）
- Electron 45.7.0（MIT License）
- CMaps、標準字型（Foxit／Liberation）、OpenJPEG、JBIG2 解碼器，
  授權全文內嵌於程式單檔中

各元件保留其原始授權。

## 授權

本專案採用 MIT License，詳見 [LICENSE](LICENSE)。

## Code signing policy

Free code signing provided by SignPath.io, certificate by SignPath Foundation.

詳見 [CODE_SIGNING_POLICY.md](CODE_SIGNING_POLICY.md)。
