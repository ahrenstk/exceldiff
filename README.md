# exceldiff 📊

> **Single-file, 100% local spreadsheet comparison directly in your browser.**

`exceldiff` runs entirely on the client side to quickly compare two `.xlsx`, `.ods` & `.csv` files based on primary keys. No server, no installation, maximum privacy.

🌐 **Available Versions:** [`exceldiff.html` (English)](exceldiff.html) | [`exceldiff-de.html` (German)](exceldiff-de.html)



*Note: The respective language is pre-configured in each file at `class App static Config`. You can easily add and contribute new languages in the code inside `class App static Translations`.*

*Download the file and open it in any modern browser to start.*

---

![exceldiff](https://raw.githubusercontent.com/ahrenstk/exceldiff/main/exceldiff.jpg)

---

## 🔒 100% Local, Private & Secure

Because `exceldiff` is a single, self-contained HTML/CSS/JavaScript file, it runs directly in your browser without any setup:

- **Run Anywhere, 100% Offline:** Launch the app instantly on any device—no installation, internet connection, or backend server required.
- **No Third-Party CDNs:** All required JavaScript libraries (`read-excel-file`, `PapaParse`, `fflate`, `tXml`) are bundled directly within the HTML source code.
- **No Server Uploads:** Your sensitive spreadsheet data never leaves your computer; all calculations and comparisons happen purely in your browser's local memory.
- **No Cookies or Tracking:** Zero cookies, no tracking scripts, and no web analytics.

---

## ✨ Features

- **Multi-Format Support:** Compare `.xlsx` (Excel), `.ods` (OpenDocument), `.csv`, and `.txt` files.
- **Zero-Setup Auto-Encoding:** Automatically detects the correct encoding (e.g., UTF-8, UTF-8 with BOM, or legacy formats like Windows-1252, ...) based on file bytes and browser language.
- **Flexible Delimiter Settings:** Delimiters are customizable in the code, or you can easily disable/replace them directly during runtime.
- **Robust Data Validation:** Automatically checks for structural issues such as mismatched columns, duplicate headers, or empty keys.
- **Smart Key Detection:** Automatically detects the best possible primary key (including composite keys) upon loading your files.
- **Duplicate Clean-up:** Consolidate duplicates in your first file using adjustable delimiter symbols.
- **Date Standardization:** Optionally auto-detect and unify various date formats (e.g., `DD.MM.YYYY` or `MM/DD/YYYY` into `YYYY-MM-DD`).
- **Dual Presentation Modes:** Toggle between a structured, interactive table grid and a raw text view.
- **High-Performance Virtual Scrolling:** Smoothly handle and scroll through huge datasets by rendering only visible elements in the browser.
- **Dynamic Column Widths:** Columns automatically adjust to their content featuring smart limits.
- **Visual Differences:** Modifications, added rows, and deleted entries are clearly highlighted using intuitive color schemes.
- **Row & Column Highlighting:** Double-click any row or column to highlight it for better visual guidance.
- **Interactive Column Handling:** Move columns on the fly (← →), toggle their visibility (− / +), or sort them directly in the browser.
- **Filtering & Search:** Built-in live search and dynamic, searchable column dropdown filters to handle large datasets easily.
- **HTML Export:** Exported comparison results remain fully interactive—including search, sorting, column rearranging, and filtering directly within the exported file.
- **CSV Export:** Fast and clean export of your cleaned text or CSV data.
- **Multi-Language Support:** Fully supports English and German interfaces and is easily extensible for other languages.


---

## 📦 Bundled Libraries & Licenses

This project uses the following open-source libraries (each under an MIT License), which are integrated directly at the end of the source code:

1. **[read-excel-file](https://gitlab.com/catamphetamine/read-excel-file)** (v9.3.31) – For reading Excel spreadsheets.
2. **[PapaParse](https://github.com/mholt/PapaParse)** (v5.7.2) – For fast parsing of CSV and text files.
3. **[fflate](https://github.com/101arrowz/fflate)** (v0.8.4) – For decompressing `.ods` archives.
4. **[tXml](https://github.com/TobiasNickel/tXml)** (v6.0.4) – For parsing XML contents within ODS files.



### 🌐 Switching to CDN (Optional)

If you prefer to use a Content Delivery Network (CDN), you can simply replace the inline-bundled library code near the bottom of the HTML file with these script tags:

```html
<!-- Alternative: Load libraries via jsDelivr CDN -->
<script src="https://cdn.jsdelivr.net/npm/read-excel-file@9.3.31/bundle/read-excel-file.min.js" integrity="sha384-QCgqzUdV13e/AHPgy9jQgAo3021rkuKHQPCwMp6vckvHpJCl6w5b9McYv/hWyYCH" crossorigin="anonymous"></script>
<script src="https://cdn.jsdelivr.net/npm/papaparse@5.7.2/papaparse.min.js" integrity="sha384-/HGnRi2Ej2h2bnS4VpWRnrB7uyzCvpJC32TbogOmorvnZYHNXz3bd73C42Msq7a2" crossorigin="anonymous"></script>
<script src="https://cdn.jsdelivr.net/npm/fflate@0.8.4/umd/index.min.js" integrity="sha384-tVg3HUkaDSHS6pOosESEd39SxG+6IPt7NnuMcE/FxDuVYHAwMpTx/gaJ8n2t1/EO" crossorigin="anonymous"></script>
<script src="https://cdn.jsdelivr.net/npm/txml@6.0.4/dist/txml.min.js" integrity="sha384-raZG4O2hDiAthyE0zTAGwxngnVaIce2mriombBAYMhoMTs06q52a4ssKG0Ps29x/" crossorigin="anonymous"></script>
```

---

## 📄 License

This project is licensed under the **MIT License**. You can find the licensing details in the `LICENSE` file.
