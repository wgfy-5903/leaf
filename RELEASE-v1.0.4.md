# Version 1.0.4 发行说明

**Web Core（HTMLCore）1.0.4 · tag `V104`**

## 统一导入导出入口与多格式支持

- 入口之合：设置里「导入或导出」折叠项取代原先分散七项，一处安放所有去留
- 导入之广：JSON / MD / TXT / CSV（RFC4180）/ ZIP（Notion·Obsidian 递归解包）/ DOCX / PDF / ENEX / HTML / eml，多文件、id 去重、逐项错误统计
- 导出之全：JSON / MD / Word / PDF / PNG / CSV（flomo 兼容）/ ZIP 全量包
- 封装之修：修正 exportDocx 手写 ZIP 头两处偏移错，导出的 Word 不再损坏

---

# Version 1.0.4 Release Note

**HTMLCore 1.0.4 · tag `V104`** — Unified import/export hub with multi-format support

- One place for everything: a single collapsible 'Import or Export' item in Settings replaces seven scattered entries
- Wide import: JSON / MD / TXT / CSV (RFC4180) / ZIP (recursive Notion & Obsidian unpacking) / DOCX / PDF / ENEX / HTML / eml, with multi-file input, id deduplication and per-file error reports
- Complete export: JSON / MD / Word / PDF / PNG / CSV (flomo-compatible) / full ZIP archive
- Archive fix: corrected two offset errors in the hand-written ZIP header of exportDocx so exported Word files are no longer corrupted

*「一叶落地，一念生根。」*
