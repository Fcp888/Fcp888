# Hi, I'm Fcp888

I build small, focused, **zero-upload local utilities** — browser apps that run offline in memory and zero-bloat CLI tools that touch only your machine. All 15 projects are MIT-licensed with automated tests and GitHub Actions CI.

## Featured Pillars

| Project | Highlights | Link |
| --- | --- | --- |
| **[pdf-redline](https://github.com/Fcp888/pdf-redline)** | Compare PDFs locally — catch changed numbers (not just pixels), Needleman-Wunsch multi-insert/delete page matching, colorblind palette, reviewer notes & resumable SHA-256 session JSON | [Live Demo](https://fcp888.github.io/pdf-redline/) |
| **[idlecut](https://github.com/Fcp888/idlecut)** | Turn long screen recordings into short, byte-capped README demos (`--preset`, `batch`, `--ignore-region`, editable JSON `--save-plan`/`--plan`) | [Repo](https://github.com/Fcp888/idlecut) |
| **[mdimg-janitor](https://github.com/Fcp888/mdimg-janitor)** | Clean up Markdown images across Typora & Obsidian (`.canvas` & YAML frontmatter protection, SHA-256 `dedupe`, WebP `--min-kb`, atomic rollback) | [Repo](https://github.com/Fcp888/mdimg-janitor) |
| **[render-sequence-check](https://github.com/Fcp888/render-sequence-check)** | Software-agnostic render frame sequence QA (PNG/JPEG/TIFF/BigTIFF/OpenEXR/WebP/BMP gaps, CRC/truncation, pure-CSS HTML timeline filters) | [Repo](https://github.com/Fcp888/render-sequence-check) |

---

## More Browser Tools · Zero Upload (GitHub Pages)

| Tool | What it solves | Live Demo |
| --- | --- | --- |
| **[zip-rescue](https://github.com/Fcp888/zip-rescue)** | Fix garbled cross-platform ZIP filenames (GBK/GB18030/Big5/Shift-JIS → UTF-8), compare two ZIPs encoding-aware (`metadata_only`/CRC), audit Zip Slip & export reports | [Open](https://fcp888.github.io/zip-rescue/) |
| **[sheet-union](https://github.com/Fcp888/sheet-union)** | Merge messy Excel/CSV/TSV folders with header detection, alias mapping, side-by-side duplicate-group diff view, issue filters, Markdown summary & 3-sheet XLSX export | [Open](https://fcp888.github.io/sheet-union/) |
| **[gha-lens](https://github.com/Fcp888/gha-lens)** | Offline GitHub Actions DAG visualizer, reusable workflow links, multi-workflow cost leaderboard, security/cost audit rules, YAML patches & PR Markdown summary | [Open](https://fcp888.github.io/gha-lens/) |
| **[slide-print-lab](https://github.com/Fcp888/slide-print-lab)** | Turn dark lecture decks and uneven scans into printable handouts with per-page preset overrides, auto-crop, N-up/booklet imposition, and offline PWA cache | [Open](https://fcp888.github.io/slide-print-lab/) |
| **[doc-ready-check](https://github.com/Fcp888/doc-ready-check)** | Pre-submission inspector & cleaner for DOCX/PPTX/XLSX/PDF (comments, notes, hidden slides/sheets, embedded thumbnail removal, `w:rsids`, External Share preset, printable checklist) | [Open](https://fcp888.github.io/doc-ready-check/) |
| **[roster-check](https://github.com/Fcp888/roster-check)** | Check student/team file submissions against a roster with per-group progress bars & filters, SHA-256 duplicate flags, Missing CSV, Markdown summary, renamed ZIPs & 4-sheet Excel | [Open](https://fcp888.github.io/roster-check/) |

## More Local CLI Tools

| Tool | Runtime | What it solves |
| --- | --- | --- |
| **[winpath-doctor](https://github.com/Fcp888/winpath-doctor)** | Python 3.10+ (stdlib only) | Diagnose Windows `PATH`/`PATHEXT` shadowing, Store aliases, invisible Unicode chars (`U+202A`), opt-in read-only PowerShell `$PROFILE` hints & `--markdown-out` with backup/rollback |
| **[livephoto-pair-check](https://github.com/Fcp888/livephoto-pair-check)** | Python 3.10+ (stdlib only) | Verify Apple Live Photo integrity & safely migrate paired assets (`copy-paired`, dry-run default) via pure-Python `ContentIdentifier` parsing (`JPEG`/`HEIC`/`MOV`, streaming `moov`) |
| **[sqlite-copy-doctor](https://github.com/Fcp888/sqlite-copy-doctor)** | Python 3.10+ (stdlib only) | Audit stopped SQLite copies for missing `-wal` sidecars, WAL salt/checksum errors, and silent row-count loss with offline HTML report & frame strip |
| **[video-timestamp-audit](https://github.com/Fcp888/video-timestamp-audit)** | Python 3.10+ · FFprobe | Spot hidden VFR, frame-interval drop spikes, and A/V offsets (`pts_time`, B-frame safe) with `--csv`, `-fps_mode cfr` snippet & SVG timeline HTML |
| **[svg-theme-audit](https://github.com/Fcp888/svg-theme-audit)** | Node.js ≥22.13 | Catch dark-mode-invisible SVGs and failing light/dark CSS variables (WCAG 2.1, `oklch`, APCA Lc), `--sarif` 2.1.0, `--allow-color`, and rollback `--fix` (`currentColor` / `media-query`) |

---

*If any of these saves you an hour, a star helps others find them.*
