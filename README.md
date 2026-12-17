# KOReader Wrapped

**English** | [繁體中文](README.zh-TW.md)

Disclaimer: This tool was developed entirely by Gemini. The user is solely responsible for providing direction and guidance.

A **100% offline, single-file** Spotify Wrapped–style reading recap generator for [KOReader](https://koreader.rocks/).

Drop in one or more `statistics.sqlite3` files from your e-readers, phones, or tablets to explore your reading year (or month), export shareable PNG cards, and merge multi-device reading histories back into a single KOReader-compatible database.

![KOReader Wrapped 2026 Summary (16:9)](screenshots/summary-16x9.png)

## Preview Cards

| Instagram Story (9:16) | Instagram Feed (4:5) |
| :---: | :---: |
| <img src="screenshots/top-books-9x16.png" width="280" alt="Top Books 9:16 Story Card" /> | <img src="screenshots/persona-4x5.png" width="320" alt="Reading Persona 4:5 Feed Card" /> |

## Features

- **100% Local & Offline** — Zero servers, zero uploads, zero external CDNs. Your reading data never leaves your device.
- **Year, Month & All-Time Views** — Switch between specific years, individual **Month Wrapped** recaps, or your entire reading history.
- **7 Wrapped Slides**
  1. Big Numbers (Total Hours, Pages Turned, Books Opened, Active Days)
  2. Top Books Podium (top 5 by reading time)
  3. Most Read Authors & Most Highlighted Books (by `book.highlights` count)
  4. Reading Persona & 24-Hour Clock
  5. Longest Reading Streak & Monthly / Daily Activity Chart
  6. Reading Speed (`pages/hr`, `s/page`) & Longest Single Session
  7. Final Summary Poster (Copy Recap + Export Merged `.sqlite3`)
- **Multi-Format PNG Exports** — Export **any slide** as a high-resolution PNG in:
  - **9:16** Instagram Story (`1080×1920`)
  - **4:5** Instagram Feed (`1080×1350`)
  - **16:9** Desktop / PC (`1920×1080`)
- **Multi-Device Merge & Export** — Load multiple `statistics.sqlite3` files at once (or use **+ Merge File**). Books are matched by `md5` (falling back to normalized title + author), events are deduplicated on `(id_book, page, start_time)`, totals are recomputed, and the merged `statistics.sqlite3` can be exported back into KOReader.
- **Bilingual UI** — Toggle between **English** and **台灣繁體中文 (Traditional Chinese)** anytime.

## Where to Find `statistics.sqlite3`

- **Android**: `/storage/emulated/0/koreader/settings/statistics.sqlite3`
- **Kobo**: `.adds/koreader/settings/statistics.sqlite3`
- **Kindle**: `koreader/settings/statistics.sqlite3`
- **Desktop (Linux / macOS / Windows)**: inside your KOReader config folder under `settings/statistics.sqlite3`

> **Tip:** Before replacing a `statistics.sqlite3` file on your device with a merged export, keep a backup copy of the original file.

## How to Use

### Option 1: Open in Your Browser (GitHub Pages)
Visit the [live GitHub Pages URL](https://nuggetechblog.github.io/koreader-wrapped/) for this repository and drop in your `statistics.sqlite3` file. Everything runs locally inside your browser tab.

### Option 2: Run 100% Offline
Download `index.html` from this repository and open it directly in Chrome, Safari, or Firefox—on desktop or mobile, even in airplane mode.

## Notes on Highlight Text

KOReader's `statistics.sqlite3` stores the **count** of highlights per book (`book.highlights`, lifetime total per book), not the actual highlighted passages or their timestamps. That's why Slide 3 ranks your most highlighted books by count without displaying random quote text.

## License

MIT — feel free to fork, customize, and share! Please keep the copyright notice and credit this repository if you build on it.
