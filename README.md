# Hi, I'm Fcp888

I build focused, **zero-upload local software** — offline browser apps that run in memory, zero-bloat CLI tools, and portable desktop apps & games. All 18 open-source projects are MIT-licensed with automated tests and GitHub Actions CI.

## Featured Pillars

| Project | Highlights | Link |
| --- | --- | --- |
| **[AI-Tank-Arena](https://github.com/Fcp888/AI-Tank-Arena)** | Offline AI battle royale for 2–32 programmable tanks — give LLMs the same prompt, paste JS strategies, share one battle report, iterate & replay frame-by-frame | [Play Online](https://fcp888.github.io/AI-Tank-Arena/) · [Repo](https://github.com/Fcp888/AI-Tank-Arena) |
| **[ppt-sentinel](https://github.com/Fcp888/ppt-sentinel)** | Cross-platform PowerPoint preflight (EN/中文) — catch 10-bit videos, missing/subset fonts, hidden slide timings & broken links with portable Windows GUI, Ribbon & CLI | [Release](https://github.com/Fcp888/ppt-sentinel/releases/latest) · [Repo](https://github.com/Fcp888/ppt-sentinel) |
| **[pdf-redline](https://github.com/Fcp888/pdf-redline)** | Compare PDFs locally — catch changed numbers (not just pixels), Needleman-Wunsch multi-insert/delete page matching, colorblind palette, reviewer notes & resumable SHA-256 session JSON | [Live Demo](https://fcp888.github.io/pdf-redline/) |
| **[idlecut](https://github.com/Fcp888/idlecut)** | Turn long screen recordings into short, byte-capped README demos (`--preset`, `batch`, `--ignore-region`, editable JSON `--save-plan`/`--plan`) | [Repo](https://github.com/Fcp888/idlecut) |

---

## Desktop Apps & Games

| [AI-Tank-Arena](https://github.com/Fcp888/AI-Tank-Arena) | [ppt-sentinel](https://github.com/Fcp888/ppt-sentinel) | [animedesk](https://github.com/Fcp888/animedesk) |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/Fcp888/AI-Tank-Arena/main/docs/arena.png" alt="AI-Tank-Arena" width="260" /> | <img src="https://raw.githubusercontent.com/Fcp888/ppt-sentinel/main/docs/images/home.png" alt="ppt-sentinel" width="260" /> | <img src="https://raw.githubusercontent.com/Fcp888/animedesk/main/docs/schedule.png" alt="animedesk" width="260" /> |
| 2–32 tank LLM coding arena (Windows EXE/MSI + standalone HTML) | Venue-ready PowerPoint preflight & USB read-back check (WPF + CLI) | Zero-server anime command center: bangumi-data, Bangumi/AniList sync & mpv/dandanplay |

## Browser Tools · Zero Upload (GitHub Pages)

| Tool | What it solves | Live Demo |
| --- | --- | --- |
| **[zip-rescue](https://github.com/Fcp888/zip-rescue)** | Fix garbled cross-platform ZIP filenames (GBK/GB18030/Big5/Shift-JIS → UTF-8), compare two ZIPs encoding-aware (`metadata_only`/CRC), audit Zip Slip & export reports | [Open](https://fcp888.github.io/zip-rescue/) |
| **[sheet-union](https://github.com/Fcp888/sheet-union)** | Merge messy Excel/CSV/TSV folders with header detection, alias mapping, side-by-side duplicate-group diff view, issue filters, Markdown summary & 3-sheet XLSX export | [Open](https://fcp888.github.io/sheet-union/) |
| **[gha-lens](https://github.com/Fcp888/gha-lens)** | Offline GitHub Actions DAG visualizer, reusable workflow links, multi-workflow cost leaderboard, security/cost audit rules, YAML patches & PR Markdown summary | [Open](https://fcp888.github.io/gha-lens/) |
| **[slide-print-lab](https://github.com/Fcp888/slide-print-lab)** | Turn dark lecture decks and uneven scans into printable handouts with per-page preset overrides, auto-crop, N-up/booklet imposition, and offline PWA cache | [Open](https://fcp888.github.io/slide-print-lab/) |
| **[doc-ready-check](https://github.com/Fcp888/doc-ready-check)** | Pre-submission inspector & cleaner for DOCX/PPTX/XLSX/PDF (comments, notes, hidden slides/sheets, embedded thumbnail removal, `w:rsids`, External Share preset, printable checklist) | [Open](https://fcp888.github.io/doc-ready-check/) |
| **[roster-check](https://github.com/Fcp888/roster-check)** | Check student/team file submissions against a roster with per-group progress bars & filters, SHA-256 duplicate flags, Missing CSV, Markdown summary, renamed ZIPs & 4-sheet Excel | [Open](https://fcp888.github.io/roster-check/) |

## Local CLI Tools

| Tool | Runtime | What it solves |
| --- | --- | --- |
| **[mdimg-janitor](https://github.com/Fcp888/mdimg-janitor)** | Python 3.10+ | Clean up Markdown images across Typora & Obsidian (`.canvas` & YAML frontmatter protection, SHA-256 `dedupe`, WebP `--min-kb`, atomic rollback) |
| **[render-sequence-check](https://github.com/Fcp888/render-sequence-check)** | Python 3.10+ | Software-agnostic render frame sequence QA (PNG/JPEG/TIFF/BigTIFF/OpenEXR/WebP/BMP gaps, CRC/truncation, pure-CSS HTML timeline filters) |
| **[winpath-doctor](https://github.com/Fcp888/winpath-doctor)** | Python 3.10+ (stdlib only) | Diagnose Windows `PATH`/`PATHEXT` shadowing, Store aliases, invisible Unicode chars (`U+202A`), opt-in read-only PowerShell `$PROFILE` hints & `--markdown-out` with backup/rollback |
| **[livephoto-pair-check](https://github.com/Fcp888/livephoto-pair-check)** | Python 3.10+ (stdlib only) | Verify Apple Live Photo integrity & safely migrate paired assets (`copy-paired`, dry-run default) via pure-Python `ContentIdentifier` parsing (`JPEG`/`HEIC`/`MOV`, streaming `moov`) |
| **[sqlite-copy-doctor](https://github.com/Fcp888/sqlite-copy-doctor)** | Python 3.10+ (stdlib only) | Audit stopped SQLite copies for missing `-wal` sidecars, WAL salt/checksum errors, and silent row-count loss with offline HTML report & frame strip |
| **[video-timestamp-audit](https://github.com/Fcp888/video-timestamp-audit)** | Python 3.10+ · FFprobe | Spot hidden VFR, frame-interval drop spikes, and A/V offsets (`pts_time`, B-frame safe) with `--csv`, `-fps_mode cfr` snippet & SVG timeline HTML |
| **[svg-theme-audit](https://github.com/Fcp888/svg-theme-audit)** | Node.js ≥20 | Catch dark-mode-invisible SVGs and failing light/dark CSS variables (WCAG 2.1, `oklch`, APCA Lc), `--sarif` 2.1.0, `--allow-color`, and rollback `--fix` (`currentColor` / `media-query`) |

---

**Find by scenario:** Submitting docs/homework → `doc-ready-check`, `roster-check`, `pdf-redline`, `slide-print-lab` · Live presentation / video / media → `ppt-sentinel`, `idlecut`, `video-timestamp-audit`, `render-sequence-check`, `livephoto-pair-check` · Dev / CI / local notes → `gha-lens`, `svg-theme-audit`, `winpath-doctor`, `sqlite-copy-doctor`, `mdimg-janitor`, `zip-rescue`, `sheet-union`

*If any of these saves you an hour, a star helps others find them.*
