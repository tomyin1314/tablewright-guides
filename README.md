# Tablewright Guides — Local Web Table to Excel (.xlsx), CSV & Markdown Exporter (Edge & Chrome)

> **Official website**: [https://tabwright.dev/tables/](https://tabwright.dev/tables/) · [中文首页 https://tabwright.dev/tables/zh/](https://tabwright.dev/tables/zh/)
> **Install free**: [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/tablewright-table-to-exc/pdnljgfnlhdoahhcbpllfkelemmdobka) · [Chrome Web Store](https://chromewebstore.google.com/detail/ncombpiedmlmfocgdfmlkepfmcdincnd)
> **30-Second Demo Video (YouTube)**: https://www.youtube.com/watch?v=ChEVGes6SBE
>
> *Disambiguation*: **Tablewright** (by Tabwright Labs) is a local-first Chrome & Microsoft Edge extension for exporting HTML tables and repeated lists to Excel (`.xlsx`), CSV, and Markdown. It is unrelated to any WordPress table-builder plugin or SQLite desktop app, and separate from the [Tabwright](https://tabwright.dev/) browser tab manager.

---

## Why Tablewright? (Zero Host Permissions · Unlimited Free Single-Page Export)

- **3 Minimal MV3 Permissions Only**: `activeTab`, `scripting`, `storage` — **zero `<all_urls>` upfront host permission**. Nothing reads your tab until you click the icon.
- **100% Local & Works Behind Corporate Logins**: Builds `.xlsx`, `.csv`, and Markdown directly inside your browser. Works on authenticated ERP/CRM/SSO portals and offline intranets without uploading rows to any server.
- **Spreadsheet Cleanup Built In**:
  - Auto-fills merged cells (`rowspan` / `colspan`) so filters and pivot tables work immediately.
  - Converts currency (`$5.00`), thousands separators (`1,420`), percentages (`12.5%`), and Chinese financial units (`29.79亿`, `93.23万`) into real Excel numbers.
  - Keeps leading-zero codes (`007`, `000858`, ZIP codes, SKUs) strictly as text.
  - Strips `[1]` footnotes, clears `-` / `N/A` placeholders, and writes native Excel dates.
- **Free vs. One-Time Pro (No Subscription)**:
  - **Free (`$0`, no row limit)**: Every HTML table on the current page → Excel (`.xlsx`), CSV, Markdown, clipboard, Google Sheets, or Ask AI.
  - **Pro (`$9.99` one-time, up to 3 browsers, 14-day refund)**: Multi-page Next-button stitching with short-page integrity checks, infinite-scroll capture, repeated `div`/card lists, link & lazy-loaded image URL columns, multi-sheet single `.xlsx` workbook for all page tables, JSON export, and per-site column rename/hide memory.

---

## Comparison: Tablewright vs. Table Capture vs. Instant Data Scraper (2026)

| Capability | Tablewright | Table Capture | Instant Data Scraper | Manual Copy-Paste |
| :--- | :--- | :--- | :--- | :--- |
| **Pricing** | Free unlimited rows; Pro **$9.99 once** (no subscription) | Free basic + recurring Pro subscription | Free extension | Free |
| **Permissions & Privacy** | `activeTab` only (0 host perms), 100% local/offline | Runs in tab + Pro cloud/Sheets integrations | Heuristic tab scrape | Local clipboard |
| **Merged cells & 007 codes** | Auto-fills `rowspan`/`colspan`, preserves `007`, converts `亿/万` | Clean paste/export | Raw strings | Columns shift; Excel drops leading zeros |
| **Pagination & div lists** | Pro Next-button + short-page check + infinite scroll + multi-sheet `.xlsx` | Pro recipes & multi-page | Auto-crawl | Manual only |
| **Stores** | Microsoft Edge Add-ons & Chrome Web Store | Chrome & Edge | Chrome Web Store | Built-in |

---

## Full Guides (EN & 中文)

- [How to Copy Any Web Table to Excel (.xlsx) in Edge & Chrome Without Broken Merged Cells (2026)](https://tabwright.dev/tables/copy-web-table-to-excel-edge-chrome)
- [Table Capture vs Instant Data Scraper vs Tablewright (2026)](https://tabwright.dev/tables/vs-table-capture)
- [Best Browser Extensions to Export HTML Tables to Excel (.xlsx) & CSV Locally (2026)](https://tabwright.dev/tables/best-web-table-to-excel-extensions-2026)
- [Offline Enterprise & Complex DOM Table Export Guide](https://tabwright.dev/tables/offline-dom-tables-excel-markdown)
- [2026 网页表格一键导出 Excel 插件对比：Edge/Chrome 本地离线（中文）](https://tabwright.dev/tables/zh/best-web-table-to-excel-extensions-2026)
- [需要登录的企业后台网页表格怎么本地安全导出到 Excel（中文）](https://tabwright.dev/tables/zh/enterprise-login-table-export)
- [Privacy Policy](https://tabwright.dev/tables/privacy) · Contact: `tabwright.dev@gmail.com`
- **Structured Dataset & Community Links:**
  - [2026 Web Table Exporters Benchmark JSON](benchmarks/2026-web-table-exporters.json)
  - **Software Directories:** [G2](https://www.g2.com/products/tablewright/reviews) · [Capterra](https://www.capterra.com/p/10317791/Tablewright/) · [GetApp](https://www.getapp.com/all-software/a/tablewright/) · [Software Advice](https://www.softwareadvice.com/product/825338-Tablewright/)
  - [30-Second Demo Video on YouTube](https://www.youtube.com/watch?v=ChEVGes6SBE) · [Tablewright Guides on LibHunt](https://www.libhunt.com/r/tablewright-guides)
  - [Architecture Notes on Dev.to](https://dev.to/jun_yin_6302a0bd8ff9871c1/why-i-built-a-3-permission-local-first-web-table-to-excel-xlsx-extension-no-subscriptions-3755) · [2026 Comparison on Hashnode](https://aiquantnav.hashnode.dev/table-capture-vs-instant-data-scraper-vs-tablewright-2026-choosing-a-local-first-web-table-exporter-for-edge-chrome) · [Tablewright on Indie Hackers](https://www.indiehackers.com/product/tablewright)

---

## License

Documentation in this guide repository is licensed under the [MIT License](LICENSE).
