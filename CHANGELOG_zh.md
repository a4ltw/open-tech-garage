# 更新日誌

## 2025-08-01

- **feat**: 調整專案架構以支援雙語（英文/中文）。
  - 將所有已翻譯的 markdown 檔案重新命名，並加上 `_zh` 後綴 (例如 `README.md` -> `README_zh.md`)。
  - 建立 `docs/en` 和 `docs/zh` 目錄，用以區分不同語言的內容。
  - 將現有的翻譯文件移動到對應的 `docs/zh` 子目錄中。
  - 從原始儲存庫下載英文原文文件，並將其放置於根目錄與新建的 `docs/en` 目錄中。

- **feat**: 處理完整文件 PDF。
  - 確認所有原始 PDF 檔案已存在於 `original_pdfs` 目錄中。
  - 將所有 PDF 檔案轉換為純文字 (`.txt`) 格式，並儲存在 `converted_mds` 目錄中。
  - 比對 `Tor.Analysis` 檔案，確認內容相同，並將一份副本移動到 `docs/completedocs/en/Tor.Analysis.md`。