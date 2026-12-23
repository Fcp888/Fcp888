# Hi, I'm Fcp888

I build small, focused, **zero-upload local utilities** for developers, students, and everyday file workflows — browser tools that run entirely offline in memory and zero-bloat CLI tools that touch only your machine.

All 11 tools below are MIT-licensed, include automated test suites, and run CI on GitHub Actions.

---

## Browser Tools · Zero Upload (GitHub Pages)

| Tool | What it solves | Live Demo |
| --- | --- | --- |
| **[zip-rescue](https://github.com/Fcp888/zip-rescue)** | Fix garbled cross-platform ZIP filenames (GBK/GB18030/Big5/Shift-JIS → UTF-8), strip `__MACOSX`, audit Zip Slip/collisions, export JSON/HTML audit reports | [Open](https://fcp888.github.io/zip-rescue/) |
| **[sheet-union](https://github.com/Fcp888/sheet-union)** | Merge messy Excel/CSV/TSV folders with header detection, alias mapping, dedup, linear-time regex validation rules, and 3-sheet XLSX audit export | [Open](https://fcp888.github.io/sheet-union/) |
| **[pdf-redline](https://github.com/Fcp888/pdf-redline)** | Offline pixel + text PDF diff with auto-alignment, curtain/flicker views, colorblind palette, in-memory page sign-off, and Markdown/PDF/HTML/JSON export | [Open](https://fcp888.github.io/pdf-redline/) |
| **[gha-lens](https://github.com/Fcp888/gha-lens)** | Offline GitHub Actions DAG visualizer, runner multiplier cost breakdown chart, security/cost audit rules, YAML patch diffs, and PR Markdown summary | [Open](https://fcp888.github.io/gha-lens/) |
| **[slide-print-lab](https://github.com/Fcp888/slide-print-lab)** | Turn dark lecture decks and uneven scans into printable handouts with per-page preset overrides, auto-crop, N-up/booklet imposition, and offline PWA cache | [Open](https://fcp888.github.io/slide-print-lab/) |
| **[doc-ready-check](https://github.com/Fcp888/doc-ready-check)** | Pre-submission inspector & cleaner for DOCX/PPTX/XLSX/PDF (comments, notes, hidden slides/sheets, media size chart, in-place compression, Markdown summary) | [Open](https://fcp888.github.io/doc-ready-check/) |
| **[roster-check](https://github.com/Fcp888/roster-check)** | Check student/team file submissions against a roster, flag SHA-256 duplicate-content files, generate reminders, batch-rename ZIPs, and export Excel audits | [Open](https://fcp888.github.io/roster-check/) |

---

## Local CLI Tools

| Tool | Runtime | What it solves |
| --- | --- | --- |
| **[idlecut](https://github.com/Fcp888/idlecut)** | Python 3.10+ · FFmpeg | Shorten visual pauses in silent screen recordings and fit GIF/WebP/MP4 demos to a hard byte budget, with platform presets and batch mode |
| **[mdimg-janitor](https://github.com/Fcp888/mdimg-janitor)** | Python 3.10+ | Audit Typora/Obsidian Markdown image links, repair broken paths, quarantine orphans, convert large images to WebP (`--min-kb`), with SHA-256 rollback |
| **[winpath-doctor](https://github.com/Fcp888/winpath-doctor)** | Python 3.10+ (stdlib only) | Diagnose Windows `PATH`/`PATHEXT` shadowing, Store aliases, invisible Unicode control characters (`U+202A`), and `setx` limits with backup/rollback |
| **[svg-theme-audit](https://github.com/Fcp888/svg-theme-audit)** | Node.js ≥22.13 | Catch dark-mode-invisible SVGs and failing light/dark CSS variables (WCAG 2.1, CSS Color 4 `hsl`/`oklch`, APCA Lc hint), export HTML/Markdown, and rollback `--fix` |

---

*If any of these saves you an hour, a star helps others find them.*
