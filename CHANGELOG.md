# Changelog

## 2025-08-01

- **feat**: Restructured project for bilingual (English/Chinese) support.
  - Renamed all translated markdown files with a `_zh` suffix (e.g., `README.md` -> `README_zh.md`).
  - Created `docs/en` and `docs/zh` directories to separate content by language.
  - Moved existing translated documents into the corresponding `docs/zh` subdirectories.
  - Fetched original English documents from the source repository and placed them in the root and the new `docs/en` directory.

- **feat**: Processed full documentation PDFs.
  - Confirmed all original PDF files are present in `original_pdfs` directory.
  - Converted all PDF files to plain text (`.txt`) format, stored in `converted_mds` directory.
  - Compared `Tor.Analysis` files, confirmed content is identical, and moved one copy to `docs/completedocs/en/Tor.Analysis.md`.