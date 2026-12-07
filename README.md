<div align="center">

<img src="app-icon.svg" alt="Folio app icon" width="96" height="96">

# Folio

**A desktop editor for [Typst](https://typst.app) documents that works like a word processor when you want it to.**

Write reports, essays, letters and assignments on real pages with a ribbon and menus,<br>or switch to the Typst source with a live preview. Runs on your computer, works offline.

[![Latest version](https://img.shields.io/github/v/release/Turtlezztz/folio-releases?label=version&style=flat-square)](https://github.com/Turtlezztz/folio-releases/releases/latest)
[![Release date](https://img.shields.io/github/release-date/Turtlezztz/folio-releases?label=released&style=flat-square)](https://github.com/Turtlezztz/folio-releases/releases/latest)
[![Status: alpha](https://img.shields.io/badge/status-alpha-d97706?style=flat-square)](#status-and-licence)

[**Download**](#download) ·
[What it does](#what-it-does) ·
[Getting started](#getting-started) ·
[Privacy](#privacy) ·
[Report a problem](#report-a-problem)

<br>

<img src="simple-mode.png" alt="Folio in Simple mode: a ribbon with font, list, alignment and style controls above a white page showing an article with numbered headings, a list, a figure and a table" width="900">

<sub>A document in Simple mode: formatting ribbon on top, the page as it will print below.</sub>

</div>

> [!WARNING]
> Folio is in alpha. Expect bugs, missing features and changes between versions. Keep backups of documents that matter, and please [report problems](#report-a-problem) you run into.

## Who it's for

Folio is for people who want well-made documents without Word and without writing in a browser tab. You don't need to know Typst: **Simple mode** looks and works like a word processor and never shows code. If you do know Typst, **Code mode** gives you the source with a live preview, completion and error checking.

Typst is a typesetting language: a document is a plain text file (`.typ`) that turns into a clean PDF. Folio has the Typst compiler built in, so you don't install anything else, and your files stay ordinary `.typ` files that open in any other Typst editor.

## Download

Folio 0.3.6 is the latest version.

| System | Download | Requirements |
| --- | --- | --- |
| macOS, Apple Silicon | [Folio-0.3.6-macos-arm64.dmg](https://github.com/Turtlezztz/folio-releases/releases/download/v0.3.6/Folio-0.3.6-macos-arm64.dmg) (disk image) · [.zip](https://github.com/Turtlezztz/folio-releases/releases/download/v0.3.6/Folio-0.3.6-macos-arm64.zip) | macOS 12 or later. Intel Macs are not supported. |
| Windows, x64 | [Folio-0.3.6-windows-x86_64.exe](https://github.com/Turtlezztz/folio-releases/releases/download/v0.3.6/Folio-0.3.6-windows-x86_64.exe) | |
| Ubuntu, Debian | [folio_0.3.6-1_amd64.deb](https://github.com/Turtlezztz/folio-releases/releases/download/v0.3.6/folio_0.3.6-1_amd64.deb) | Ubuntu 24.04 or later, Debian 13 or later |
| Fedora | [folio-0.3.6-1.x86_64.rpm](https://github.com/Turtlezztz/folio-releases/releases/download/v0.3.6/folio-0.3.6-1.x86_64.rpm) | Fedora 40 or later |
| Arch Linux | [folio-0.3.6-1-x86_64.pkg.tar.zst](https://github.com/Turtlezztz/folio-releases/releases/download/v0.3.6/folio-0.3.6-1-x86_64.pkg.tar.zst) | |
| Other Linux, x64 | [Folio-0.3.6-linux-x64.tar.gz](https://github.com/Turtlezztz/folio-releases/releases/download/v0.3.6/Folio-0.3.6-linux-x64.tar.gz) | glibc 2.39 or later |

All Linux builds need a Vulkan graphics driver. Most systems have one; if Folio doesn't start, install `mesa-vulkan-drivers` (Ubuntu, Fedora) or `vulkan-radeon`, `vulkan-intel` or `nvidia-utils` (Arch).

### Opening it the first time

Folio isn't notarized by Apple or signed for Windows yet, so both systems warn you the first time:

- **macOS:** open the disk image and drag Folio to Applications. The first time you open it, macOS blocks it. Go to **System Settings › Privacy & Security**, scroll down to the message about Folio and click **Open Anyway**.
- **Windows:** SmartScreen may say "Windows protected your PC". Click **More info**, then **Run anyway**.

Step-by-step commands for every system are under [Install](#install) at the end of this page.

## Two ways to write

Both modes edit the same files. On first launch Folio asks how you want to write, and you can change your mind later.

**Simple mode** is for everyone. You type on pages that look exactly like the exported PDF, with a ribbon (Home, Insert, Math, References, Layout, Review, View) instead of markup. Parts of a document that Simple mode can't edit as text, such as a custom diagram, are shown as they will print and kept unchanged.

**Code mode** is for people who know Typst: the `.typ` source on one side, the live preview on the other.

To switch from Simple to Code mode, turn on **Settings › Advanced › Show Typst source (for experts)**. In Code mode, the **Simple | Code** switch in the title bar takes you back.

## What it does

### Writing in Simple mode

| Feature | What it does |
| --- | --- |
| **Start from a template** | Blank document, Letter, Report, Essay, Résumé, Meeting Notes or Newsletter. |
| **Format text** | Fonts, sizes, colours, highlighting, styles (Title, Heading 1–3, Quote and more), lists and checklists, alignment, line spacing and Format Painter. |
| **Tables** | Insert from a grid, merge and split cells, table styles, and drag column borders on the page. |
| **Pictures** | Insert from a file or paste one in; it is saved into the project. Add numbered captions. |
| **Equations** | Edit them on the page like in Word: type `a/b` for a fraction and press Tab to move between parts, or pick a structure from the Math tab. |
| **Calculations** | Calculate, Solve, Simplify, Differentiate and Integrate the maths in your document, with a decimal comma and degrees or radians if you prefer. Plots and a triangle solver are included and work offline. |
| **References** | Table of contents, footnotes, cross-references, and citations from your own sources in APA, IEEE, MLA, Chicago and other styles. Add a book, article or website with a form; no bibliography file editing needed. |
| **Page layout** | Margins, paper size, orientation, headers and footers, page numbers and section breaks. |
| **Word documents** | Open a `.docx` and Folio makes a new Typst document next to it, leaving the Word file untouched. Tracked changes can be accepted or kept as comments. Export any document back to `.docx`. |
| **Prepare for Exam** | Checks that everything the document needs is on this computer, so it still works without internet. |

### Writing in Code mode

| Feature | What it does |
| --- | --- |
| **Live preview** | Updates as you type and keeps your zoom and position. If there is an error, the last good preview stays up and the Problems panel shows where it is. |
| **Editor help** | Completion, hover help, go to definition and Format Document, from the Tinymist language service. |
| **Preview and source together** | Jump from a place in the preview to its source and back. |
| **Formatting commands** | Bold, italic, links, figures, tables, citations and a Document Style dialog for paper, margins, font and spacing. Each is one undo step. |
| **Packages** | Browse and search Typst Universe, install a package and add its `#import` line in one click, or start a project from a Universe template. |
| **Projects** | A file tree, a chosen main file, and an outline and word count that follow `#include` across files. |
| **Keyboard** | Search Everywhere for every command and setting, rebindable shortcuts, and an optional Vim mode. |

### In both modes

| Feature | What it does |
| --- | --- |
| **Spelling** | Checked in the document's own language. US English is included and more than 50 other languages can be downloaded. |
| **Comments** | Comment on parts of a document and resolve them from a Comments panel. |
| **Export** | PDF of exactly what you see, including unsaved changes, or a Word document. |
| **Safe saving** | Autosave two seconds after you stop typing, crash recovery, and no silent overwrites when another program changes a file. Details below. |
| **Assistant** (optional) | Chat about your document with your own API key (Anthropic, OpenAI, OpenRouter or a compatible server). Every change it makes is shown so you can accept or reject it. |
| **External agents** (optional) | Let Claude Code, Codex or another MCP client work with the open document. Their edits go through the same accept or reject step. Off by default. |
| **Languages** | The interface is in English or Danish. |

## Getting started

1. Download Folio for your system from the [table above](#download) and install it.
2. Open Folio and choose **Simple** (recommended if you're new to Typst) or **Code**.
3. Folio may offer to download a few components: the PDF renderer, the Typst language service and the Typst documentation (about 55 MB in total). Accept if you're online; you can also do it later in **Settings › Components**.
4. Pick a blank document or a template, or open an existing `.typ` file, folder or Word document. New projects go in `Documents/Folio Projects` unless you choose another folder in Settings.
5. Write. Folio saves for you, and **Export** turns the document into a PDF or Word file.

## Your files are safe

- Saving writes a complete new file before replacing the old one, so a failed save never leaves half a document.
- Unsaved work is snapshotted every few seconds. After a crash, Folio offers to restore it.
- Autosave runs two seconds after you stop typing and when you switch to another window. Change or turn it off in **Settings › Files & Saving**.
- If another program changes a file you have unsaved edits in, Folio shows the differences and lets you choose. Nothing is overwritten without asking.
- Line endings and encodings are kept as they were.

## Privacy

Folio is a local editor. Your documents stay on your computer, and nothing is sent anywhere unless you do one of these:

- **Download something:** a spelling dictionary, a package, a missing component, or the Typst Universe catalogue. These requests go to the servers that host them.
- **Use the assistant:** your messages and the files it reads go to the API provider you chose.
- **Connect an external agent:** the agent can read the open document, and it decides what to send to its own AI provider.
- **Open a figure in GeoGebra:** if the GeoGebra app isn't installed, the figure opens on geogebra.org in your browser.
- **Report an issue:** see [below](#report-a-problem). Nothing is posted until you submit the issue on GitHub yourself.

The assistant and external agents are off until you set them up.

## Report a problem

In Folio, choose **Help › Report an Issue**. It shows a short report (Folio's version, your system, its components, settings and recent log) that you can read, copy or save, and a button that opens a pre-filled issue in [this repository](https://github.com/Turtlezztz/folio-releases/issues). The report never contains your document's text, and file names, paths, email addresses and keys are removed unless you choose to include file names and paths.

You can also [open an issue](https://github.com/Turtlezztz/folio-releases/issues/new) directly. Posting one needs a GitHub account.

## Status and licence

Folio is in alpha and developed mainly on macOS. The Windows and Linux builds are newer and less tested, so problem reports from those systems are especially useful.

Not there yet:

- Builds are not signed or notarized, hence the warnings above.
- No build for Intel Macs.
- Shared editing with other people is being built but not available yet.

Folio is free to download. Its source code is not public, and no licence has been chosen for it yet. Each download includes the notices and licences of the third-party software it contains, including the [Typst](https://github.com/typst/typst) compiler.

## Older versions and checksums

Every version is on the [Releases](https://github.com/Turtlezztz/folio-releases/releases) page. [SHA256SUMS.txt](https://github.com/Turtlezztz/folio-releases/releases/download/v0.3.6/SHA256SUMS.txt) lists the SHA-256 checksum of this version's files (all except the Windows file, which was added later).

---

## What's new in 0.3.6

- **Simple mode works like Word and never shows code.** Pages always match the exported PDF. Content Folio can't edit as text shows as its picture, and a part with a mistake shows a "Couldn't show this part" card you can repair or keep as text. Navigation, search, comments, spelling and the assistant show the text the reader sees.
- **Equations edited on the page.** A Word-like equation editor: type `a/b` for a fraction and press Tab to move between slots, with a structures gallery on the Math tab. The math dialogs use the same field.
- **Captions, cross-references and bookmarks.** Insert Caption, Cross-reference and Bookmark dialogs that list items by their text, with field shading (View › Field Shading) and F9 to update.
- **Tables, styles and properties.** Merge and split cells, cell alignment, table styles and column widths you drag on the page. Modify Style, Document Properties with the template's settings, heading numbering, section breaks and header/footer options. Clicking an object shows its settings in a Properties pane, and Insert › Objects lists built-in objects and add-ins.
- **Word import and export.** Tracked changes in a Word file can be accepted or kept as suggestions. Exported equations are Word equations, and cross-references are Word fields.
- **Join a shared document in the app** by pasting its link. Comments and replies are shared in Simple mode collaboration too.
- **Pasted images are saved into the project.**
- **Smoother scrolling.** Momentum scrolling on touchpads, an animated jump from the preview to the code, and the preview keeps your reading position when you resize or zoom.
- **Vim mode.** Command completion and Folio commands, and yanks and the cursor stay in sync with the system clipboard.
- **Fixes.** Commits without a message, Simple view keeps its scroll position when compiling fails, and Unicode text after an editor sync no longer breaks.

## Install

On first launch Folio offers to download its PDF renderer (PDFium), language service (Tinymist) and the Typst documentation (about 55 MB). You can also do that later in Settings › Components.

**macOS (Apple Silicon):** open `Folio-0.3.6-macos-arm64.dmg` and drag Folio to Applications. Folio is not notarized yet, so macOS blocks it the first time. Go to System Settings › Privacy & Security and click **Open Anyway**.

**Windows (x64):** run `Folio-0.3.6-windows-x86_64.exe`. It is not signed yet, so SmartScreen may show "Windows protected your PC". Click **More info › Run anyway**.

**Ubuntu / Debian:** `sudo apt install ./folio_0.3.6-1_amd64.deb`

**Fedora:** `sudo dnf install ./folio-0.3.6-1.x86_64.rpm`

**Arch Linux:** `sudo pacman -U folio-0.3.6-1-x86_64.pkg.tar.zst`

**Other Linux:** unpack `Folio-0.3.6-linux-x64.tar.gz` and run `folio-0.3.6/folio`. The `share/` folder holds a desktop entry and icons for `~/.local/share`.

The Linux packages need glibc 2.39 or newer (Ubuntu 24.04, Fedora 40, Debian 13 or later) and a Vulkan driver (`mesa-vulkan-drivers` on Ubuntu and Fedora, `vulkan-radeon`/`vulkan-intel`/`nvidia-utils` on Arch).

`SHA256SUMS.txt` lists the checksum of every file except the Windows one, which was added later.
