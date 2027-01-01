# TidyFrame

Full manual. Short version: [README.md](../README.md)

**Offline photo sorter for Windows.** TidyFrame finds exact copies, similar pictures, broken files and technically unusable photos in a photo folder, groups the rest by what the pictures show (documents, screenshots, food, nature, ...) and moves everything into tidy subfolders. It never deletes anything, and every run can be undone.

![TidyFrame after an analysis: groups found, results, PC load](../images/window-main.png)

*After “Analyze” (demo pictures): the groups TidyFrame found by itself, what would be moved, and the PC load. Nothing has been changed yet.*

## Download

Get the newest version from [Releases](https://github.com/wikischwemler-ops/TidyFrame-releases/releases/latest):

- `TidyFrame-Setup-<version>.exe`: installer (no administrator rights needed, English and German).
- `TidyFrame-<version>-windows-x64.zip`: portable version; unpack it and start `tidyframe.exe`.

Requirements: Windows 10 or 11 (64-bit). The AI analysis uses the graphics card if possible (DirectML, any vendor) and otherwise the processor.

From version 0.3.1 on, TidyFrame can update itself: **Check for updates**, then **Install now**.

## What TidyFrame does

TidyFrame tidies up a folder of photos (for example an old phone backup) so that you only have to look at what matters. You choose a folder; TidyFrame looks at every image and proposes where it belongs:

| Finding | How it is recognised | Folder (English / German) |
|---|---|---|
| **Exact copies** | Same content byte for byte (BLAKE3 hash), no matter the file name. The oldest file (on a tie the one with the shortest path) stays, the copies are moved | `_duplicates_2_delete` / `_duplikate_2_delete` |
| **Similar images** | Nearly the same picture (perceptual hash, every pair confirmed by a finer check): edited, resized or burst shots. No chains: a picture only joins a set when it is similar to the original itself; plain images (sky, black frames) are never “similar” | `similar_to_review/<original>` / `aehnlich_zum_pruefen/<original>`, one folder per original |
| **Broken files** | The image cannot be decoded | `errors` / `fehler` |
| **Unusable photos** (optional, culling) | Measured, no AI: nowhere sharp (the sharpest region counts, so a subject in front of a blurred background stays), shaken, badly under- or overexposed, misfires. Screenshots, charts and documents are never called overexposed. You review every photo afterwards | `rejected/<reason>` / `aussortiert/<grund>`; kept photos: `selected` / `verwendet` |
| **Content groups** (on by default) | A local AI model (CLIP) looks at each image and recognises what it shows. Topics such as documents and receipts, screenshots, food, electronics, people, children, animals, vehicles, nature, beach become groups by themselves when enough photos match them. A person counts more than the place (a child on the beach goes to children). **Analysis depth** fast / normal / thorough. You decide which groups to keep and how they are called | `subjects/<group>` / `motive/<gruppe>` |
| Everything else | Unique pictures without a sure group | stays where it is |

How it works for you:

1. **Choose a folder.** Nothing starts by itself.
2. **Analyze.** A dialog asks what should be judged (similar images, content groups, which criteria for unusable photos and how strict). TidyFrame only shows what it would do: counts, example pictures (original next to copy) and every decision with its reason in the log. No file is touched. A timeline shows every stage from the folder to “Review”.
3. **Review** (when unusable photos are searched): every photo with a green tick (keep) or a red cross (sort out). Arrow keys move, J/Y keeps, N sorts out, Space toggles, Ctrl + mouse wheel zooms, H/D shows it brighter or darker, L/R turns the view by 90° when the camera's rotation is wrong. The files themselves are never changed.
4. **Choose the groups.** Tick the content groups you want and rename them if you like (e.g. “documents” → “Receipts 2024”).
5. **Sort.** The files are moved into the folders. **Nothing is ever deleted**; every move is written to a journal, and “Undo last run” puts everything back.

More tools:

- **Move all to root** pulls every photo and video out of all subfolders back into the chosen folder and removes the empty folders, to sort again from scratch (undo works).
- **Check for updates** asks for a newer version only when you click it; **Install now** downloads it, checks its SHA-256 checksum, installs it and restarts TidyFrame.

![A newer version was found: install it with one click](../images/window-update.png)

*“Check for updates” found a newer version: “Install now” or open the download page.*

## Features

- Runs completely offline on your PC: no cloud, no account, no Python. The only network access is “Check for updates”, and only when you click it.
- Fast in stages: cheap checks first, exact checks only for unclear cases; results are cached, so a second run is quick and an interrupted run continues.
- AI analysis on the GPU (DirectML, any vendor), with a CPU fallback.
- Load gauges for CPU, RAM, GPU and disk; sliders decide how much of the PC TidyFrame may use (by default CPU 75 %, GPU 80 %). History chart of the last 5 minutes: click a signal in the legend to hide it, double-click to see only that one.
- **Reset to defaults** puts all settings back.
- Camera RAW files (NEF, DNG, ARW, CR2, …) through the JPEG preview the camera embedded; the raw data is never touched.
- Log viewer: every decision with its reason, filterable, can be copied and saved; additionally `.tidyframe/log.txt` in the folder.
- English and German (UI and folder names); switch with EN/DE or `--lang de`.
- Command line with a live dashboard for scripts.
- Version shown in the title; the program icon is embedded in the EXE.

Planned: HEIC (iPhone photos in HEIC format stay where they are for now). 

This repository holds only the published builds; the source code is kept in a private repository. License: MIT.
