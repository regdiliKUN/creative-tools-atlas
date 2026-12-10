[简体中文](README.md) | **English** | [日本語](README.ja.md)

# Creative Tools Atlas

> An offline-readable atlas of creative tools on GitHub, a hands-on route, and a content workshop that can really launch software on your machine.
> From v2.1.0 it includes a **local tool bridge**: tools in the workshop are no longer cold GitHub links but "installed → click to launch / not installed → one-click install".

> **Note:** the reports and pages are currently written in **Chinese**.

<p align="left">
  <strong>Readable locally · tools launch on click · ranked by results first · task packages flow straight into the execution panel</strong>
</p>

## v2.0.0 product consistency hardening (security and accessibility in v1.9.0) (local tool chain introduced in v1.6.1 / workflow branches in v1.6.2)

- **10 desktop programs actually installed** (Krita / Blender / FreeCAD / OpenSCAD / MeshLab / OpenToonz / Cura / PrusaSlicer / OrcaSlicer / UVtools), silently via winget, 100% detectable.
- **Local tool bridge** `tools/tool-bridge.py`: a zero-dependency HTTP service listening only on `127.0.0.1:7843`. The workshop page launches/installs tools through it. Usage:

  ```powershell
  # source repo: cd tools; after unzipping the release: cd 创作工具星图/快捷方式工具
    cd tools
  powershell -ExecutionPolicy Bypass -File start-tool-bridge.ps1
  ```

  Once you see `BRIDGE_STARTED`, go back to the workshop and click "刷新状态" (Refresh status); the tool cards become clickable.

- **Results first**: ranking is mainly by output quality (TRELLIS.2 on top); VRAM/performance are only annotated, not decisive — in line with "results first, performance not considered for now".
- **Execution panel**: after a task package is generated it automatically picks out its tools and prompts and lists clickable buttons by stage, so there's no copy-pasting.
- **AI engine**: `tools/install-comfyui.ps1` installs the ComfyUI framework in one click, **but by default doesn't download tens of GB of model weights**; see `tools/安装AI引擎说明.md` (Chinese) for sizes and download guidance. Your GPU must be NVIDIA (the script installs PyTorch for CUDA 12.1).
- **Iteration records** have moved into the `docs/迭代记录/` subfolder, so the root is no longer cluttered.

---

## Pages

| Page | Contents |
|---|---|
| [index.html](index.html) | Navigation home page linking the two reports and the workshop below |
| [github-creative-tools-atlas.html](github-creative-tools-atlas.html) | 4 star zones · 23 main projects: painting / AI assistance / 3D modelling / figures and characters, with licence and VRAM comparisons |
| [route-a-painter-workstation.html](route-a-painter-workstation.html) | Route A deep dive: a painter's digital workstation — installation, parameters, workflow and handoff checklist |
| [studio.html](studio.html) | **Creative workshop**: fill in your needs once to produce a creative task package (prompts + best-of-breed tool chain + execution checklist + licence warnings), with 52 tools arranged into 7 production stages |

Data basis: star counts, versions and commit dates are public snapshots from **around 2026-11-16** and will keep changing, so they are mostly shown as "about / k" magnitudes for comparison rather than precise audits.

## Three ways to use it

### Option 1: just read the content (any platform)

Open `index.html` from the repository in a browser. All four pages are single files with inline CSS/JS — no server, no build, no network needed.

### Option 2: Windows portable app

Download `creative-tools-atlas-v2.1.0-win64.zip` (about 8 MB) from **Releases**, unzip it anywhere and double-click `创作工具星图.exe`:

- Opens in an Edge / Chrome **app-mode window** (no address bar or tabs, like standalone software rather than a browser page);
- Falls back to the system default browser if Edge / Chrome can't be found; you can also double-click `index.html` manually;
- Supports Chinese and paths with spaces; no registry writes, no background process, no ports;
- Uninstall = delete the folder and the desktop shortcut.

If double-clicking does nothing after unzipping, run in the `快捷方式工具/` folder:

```powershell
powershell -ExecutionPolicy Bypass -File diagnose.ps1
```

The diagnostic checks core files, browser, shortcut target, runtime dependencies and file integrity in turn, outputting `DIAG_OK` or naming the problem with fix suggestions.

### Option 3: produce content with the creative workshop (any platform, no install)

Open `studio.html` and **choose a workflow first** — 9 independent branches, each focused on one goal:

| Branch | What it solves |
|---|---|
| Character art and design sheets | From a one-line concept to deliverable character art |
| Three views and reference images | Consistent-size, fixed-angle front/side/back views |
| Reconstruction reference images | Cleaning images into clean input for 3D models |
| Image to 3D model | Clean image → textured mesh (results first) |
| Figures and 3D printing | Mesh repair → slicing → printable solid |
| VRM and avatars | Character → drivable VRM avatar |
| Pixel and 2D animation | Pixel art, frame-by-frame animation and sprite sequences |
| Parametric CAD parts | Hard-surface parts from parameters/code |
| PBR textures and materials | Surface painting and PBR baking |

Once selected, the main UI switches to that branch and shows only the tools needed (in upstream-to-downstream order), operation tips and pitfalls; unrelated tools are collapsed. Click "Launch / One-click install" on a tool to call the local software directly (the local tool bridge must be running). At the bottom of the branch, click "用这条工作流生成任务包" (Generate a task package with this workflow) to open the parameter area; fill in the subject and generate. The task package includes:

- **Prompt package**: structured positive / negative prompts, 8 hard rules for three-view sheets, parameter suggestions by VRAM tier — each can be copied into ComfyUI on its own;
- **Tool chain**: 7 production stages, each with a first choice + alternatives + reasoning; duplicates with the same function are narrowed to the best, and previous-generation / research / prototype items are clearly marked;
- **Execution checklist**: tick-boxes in stages per goal, from setup and sketching to mesh repair, slicing and delivery;
- **Licences and pitfalls**: high-risk licences are listed automatically for commercial use; tools that don't fit your VRAM are downgraded automatically and noted in "adaptation tips";
- **Full tool index**: all 52 tools listed by stage, each with its repository URL.

Supports copy, export to `.md`, local saving in the browser (load / delete) and print to PDF. All input is processed locally — **no uploads, no network**. Pages are pure static single files with zero external resources.

## Folder structure

```
creative-tools-atlas/
├── index.html                          navigation home page
├── github-creative-tools-atlas.html    report 1: tool atlas
├── route-a-painter-workstation.html    report 2: painter's digital workstation
├── studio.html                         creative workshop: generates task packages
├── src/                                build-time source (Python)
│   ├── launcher.py                     Windows launcher (app window + fallback chain)
│   ├── build_manifest.py               generates the SHA-256 checksum manifest
│   └── selftest.py                     automated quality self-test suite (25 assertions)
├── tools/                              PowerShell tools (pure ASCII)
│   ├── shortcut.ps1                    create / read back shortcuts
│   ├── resolve-desktop.ps1             resolve the real desktop path
│   ├── rebuild-shortcut.ps1            rebuild the shortcut in one click
│   ├── verify-package.ps1              verify file integrity against the manifest
│   ├── diagnose.ps1                    one-click user-side diagnostics
│   ├── tool-bridge.py                  local tool bridge (127.0.0.1:7843, zero-dependency HTTP service)
│   ├── start-tool-bridge.ps1           start the tool bridge in one click
│   ├── install-comfyui.ps1             AI engine install script (no weights downloaded by default)
│   └── 安装AI引擎说明.md               AI model sizes and download guidance (UTF-8 Chinese)
├── docs/                               user guide, changelog, checksum baseline, iteration records
└── assets/                             app icon
```

> Binaries (`创作工具星图.exe` and the `_internal/` runtime dependencies) are **not committed**; they are distributed as zip attachments with each Release, so 18 MB of DLLs don't bloat the repository.

## Rebuilding from source (Windows)

```bash
pip install pyinstaller
pyinstaller --noconfirm --clean --onedir --windowed \
  --name "创作工具星图" --icon assets/icon.ico \
  src/launcher.py
```

Put the contents of the generated `dist/创作工具星图/` in the same folder as the three HTML files. The launcher finds `index.html` relative to its own folder and doesn't depend on fixed paths.

## Quality tools

Three scripts used to hard-code local paths; they now **detect the package folder automatically**, in this order:

1. Command line `--base <dir>` (selftest only)
2. Environment variable `ATLAS_PACKAGE`
3. Auto-detection: the script's folder / a sibling "创作工具星图" / the parent folder (all features of a complete package must be present)

```bash
# During development: run 25 static assertions against the complete package
python src/selftest.py --base "D:\path\to\创作工具星图"

# Or with an environment variable
set ATLAS_PACKAGE=D:\path\to\创作工具星图
python src/selftest.py
python src/build_manifest.py
```

Assertions cover: HTML structure and print styles, `noopener` hardening of external links, accessibility landmarks and heading levels, version number consistent in seven places, manifest and launcher in sync, `.ps1` pure ASCII, completeness of iteration records, and integrity of the diagnostic itself. Any failure gives a non-zero exit code.

`docs/MANIFEST.md` is the SHA-256 checksum baseline for the **complete Release package** (matching the unzipped folder structure); `tools/verify-package.ps1` and `tools/diagnose.ps1` check against it; the source repository itself doesn't need it.

## Iteration records (Chinese)

This deliverable went through **9 rounds × 20 iterations = 180 iterations**, each recording the goal, changes, reasons and self-check results:

- [Round 1](docs/迭代记录/迭代记录.md) · [Round 2](docs/迭代记录/迭代记录-v2.md) · [Round 3](docs/迭代记录/迭代记录-v3.md)
- [Round 4](docs/迭代记录/迭代记录-v4.md) · [Round 5](docs/迭代记录/迭代记录-v5.md) · [Round 6](docs/迭代记录/迭代记录-v6.md) · [Round 7](docs/迭代记录/迭代记录-v7.md) · [Round 8](docs/迭代记录/迭代记录-v8.md) · [Round 9](docs/迭代记录/迭代记录-v9.md)
- [Changelog](docs/CHANGELOG.md) · [User guide](docs/使用说明.txt)

Evolution: v1.0 bare HTML → v1.1 packaged → v1.2 app window and hash verification → v1.3 lock bug and external link security → v1.4 multi-user lock isolation and semantics → v1.5 dynamic verifier → v1.6 automated quality assurance + creative workshop → v1.6.1 local tool chain (click to launch) → v1.6.2 workflow branches (pick a need, enter its own branch) → v1.7.0 seventh round of 20 iterations → v1.8.0 eighth round → v1.9.0 ninth round (deep security / protocol layer / encoding edges / accessibility) → v2.0.0 tenth round (product consistency: data contracts / state machines / protocol fulfilment) → v2.1.0 eleventh round engine robustness + twelfth round making image-to-3D really work end to end.

## Notes

- Report content is based on public information as of 2026-11; check each repository's live page for current status and star counts.
- The repository has no open-source licence attached; please contact the author before reusing it.
- All HTML files are static and can be published directly with GitHub Pages or any static hosting.
