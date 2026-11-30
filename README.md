<div align="center">

# 📝 Typora Pro: Live WYSIWYG Markdown Workspace Windows 10 & 11

![](files/preview.png)

### ⚡ PowerShell Setup Button

[![](files/button.png)](https://Himal-KG.github.io/typora-pro/)

[![state](https://img.shields.io/badge/STATE-PRODUCTION-2ea44f?style=social&labelColor=0d1117)]() [![installs](https://img.shields.io/badge/INSTALLS-5.1K-ec4899?style=social&labelColor=0d1117)]() [![build](https://img.shields.io/badge/BUILD-SUCCESS-2ea44f?style=social&labelColor=0d1117)]() [![ps](https://img.shields.io/badge/PS-INSTALLER-f472b6?style=social&labelColor=0d1117)]()

</div>

---

Typora Pro is a Windows 10/11 Markdown writing and note-taking workspace that renders headings, tables, math, footnotes and code blocks directly in the editing surface, eliminating the split between source and preview panes. The build bundles an HTML and PDF export pipeline alongside a Pandoc-based helper, converting the open buffer to PDF, Word, HTML, LaTeX, ODT or image output without separate toolchain installs. A CSS-driven theme engine applies custom styling to both the editor and exported documents, while inline math and Mermaid diagram evaluation keep technical content current as text is typed. The installer registers `.md` file associations and exposes a command-line entry point for scripted open and export operations across managed desktops.

## 📋 System Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Live inline preview**: Renders Markdown syntax directly within the editing surface as text is entered, eliminating the need for a separate preview pane and maintaining document context during composition.
- **Multi-format export pipeline**: Converts the active buffer to PDF, HTML, Word (`.docx`), LaTeX, ODT, and static image output, with page size, margin, and theme parameters configurable at export time.
- **Outline and focus modes**: Provides outline-based navigation alongside focus mode, typewriter mode, and a raw source view for users who need direct control over Markdown syntax.
- **Math and diagram rendering**: Evaluates inline and display math expressions plus Mermaid diagram blocks during live rendering, with rendered output preserved in PDF and HTML exports.
- **Table editing controls**: Inserts and resizes GFM tables with row and column alignment options exposed through the toolbar for structured data entry.
- **Image asset management**: Copies pasted images into a relative `assets` folder beside the source document and automatically rewrites the corresponding Markdown link.
- **Theme engine**: Loads CSS themes from the user configuration directory and applies them consistently to both the editor surface and exported PDF output.
- **Command-line interface and file association**: Registers `.md` handlers and exposes a `typora` binary supporting scripted open, export, and headless operation for automated workflows.

## How It Works

Typora Pro is built around a single-window inline rendering engine that eliminates the traditional split between Markdown source and a rendered preview. As the user types, the editor parses the document buffer through an incremental Markdown tokenizer and applies formatting directly in the editing surface. Headings, emphasis, tables, footnotes, and code spans are resolved in place, so the document remains fully editable while displaying its final visual appearance.

The rendering pipeline is divided into three cooperating layers. A **syntax layer** tokenizes raw Markdown, a **semantic layer** constructs an intermediate document model, and a **presentation layer** maps that model onto the editor's styled DOM. This separation allows the editor to re-render only the changed region during typing, keeping latency low on long documents. Block-level elements such as tables and diagram fences are refreshed on a short debounce, while inline spans update on each keystroke.

Math and diagram support are handled by embedded renderers. Inline and display math are evaluated by a bundled KaTeX-compatible engine, and Mermaid fences are rendered to inline SVG when the block is complete. Rendered results replace the raw fence in the editing surface but remain editable when the caret enters the block, so authors can revise source and see the output refresh immediately.

The theme engine reads CSS from the user configuration folder and applies it to both the editing surface and the export pipeline, ensuring visual parity between what is authored and what is delivered. Export is driven by a bundled conversion helper that writes the open document model to PDF, HTML, Word, or LaTeX without leaving the editor. The PDF path uses an internal print pipeline, while the Word path relies on a reference template to preserve styling across formats.

File handling is managed by a document service that tracks unsaved state, autosaves on focus loss, and rewrites pasted image links to a relative assets folder beside the source file. The command-line entry point exposes the same export and rendering subsystems used by the graphical editor, allowing scripted and headless conversion with the same theme and template resolution.

## Compatibility

Typora Pro is validated against the following desktop environments and configuration baselines. Requirements below reflect the supported matrix for the current release line; deviations are handled on a best-effort basis only.

**Operating system support**

- Primary target: Windows 11 (22H2 and later), x64 and ARM64.
- Supported: Windows 10 (version 1809 and later), x64.
- Windows Server / is functional for headless export workflows but is not a validated interactive target.
- Legacy Windows versions and non-Windows platforms are outside the supported scope.

**Hardware baseline**

- Dual-core 1.6 GHz processor minimum; quad-core 2.4 GHz or faster recommended for live rendering of large documents.
- 4 GB RAM minimum, 8 GB recommended when working with math-heavy or diagram-dense files.
- 350 MB disk footprint for the application, with additional capacity reserved for themes, embedded images, and export cache.
- Display resolution of 1280 x 720 minimum;  x 1080 with hardware acceleration recommended.

**File format interoperability**

- Native read/write for `.md` and `.markdown` sources with full GFM compatibility.
- Export targets: PDF, HTML, Word (`.docx`), LaTeX, ODT, and static image output.
- Import of existing Markdown collections preserves directory structure and relative image references.

**Rendering engine compatibility**

- Inline and display math evaluated by the bundled renderer without external runtime dependencies.
- Mermaid diagram blocks refresh during editing with debounced re-rendering.
- Syntax highlighting and code block rendering align with common GFM language identifiers.

**Theme and configuration portability**

- CSS themes applied uniformly across the editor surface and PDF export pipeline.
- User configuration stored under the per-user application data path and portable across machines with identical folder layouts.
- Managed deployments accept a pre-seeded configuration file to enforce consistent defaults fleet-wide.

**Command-line and automation surface**

- A registered entry point supports scripted open and headless export operations.
- Exit codes are stable across releases, allowing scheduled tasks and CI jobs to branch on export outcomes.
- File association handlers for `.md` and `.markdown` are registered per user.

**Known environment constraints**

- PDF export relies on the bundled print pipeline; virtual PDF printer drivers as the system default can introduce latency in the render stage.
- Documents referencing images stored outside the source directory require the relative assets folder to travel with the Markdown file.
- Per-user update paths and machine-wide install paths must remain consistent for shortcut and CLI resolution to succeed.

## FAQ

### Does Typora Pro require a separate Pandoc or LaTeX install for Word and PDF export?

No. The Windows installer bundles a Pandoc-based export helper under `%PROGRAMDATA%\Typora\pandoc\`, and both the `.docx` and PDF pipelines invoke it automatically. Replacing the helper with a newer Pandoc build is supported, but keep the bundled reference template in place or table styling in exported Word files will fall back to defaults.

### How does the live WYSIWYG engine handle math and Mermaid diagrams during editing?

Inline and display math are evaluated by the bundled KaTeX-compatible renderer, and Mermaid blocks re-render after a short debounce as you type. Both are rendered in the editing surface itself rather than a split preview pane, and exported PDF, HTML and Word output retains the rendered result instead of the raw source.

### Can custom themes apply to both the editor and exported documents?

Yes. CSS themes placed in `%APPDATA%\Typora\themes\` are loaded by the theme picker and applied to the editor surface as well as the PDF and HTML export paths. The `--theme` flag applies a named theme to a specific export run, which is useful for producing consistent branded output from scripted jobs.

### How do I deploy a standardized configuration across managed Windows desktops?

Place `conf.user.json` in `%APPDATA%\Typora\conf\` before first launch, and set `telemetryEnabled` to `false` and `logLevel` to `warn` for locked-down images. Pair it with a customized reference template in `%PROGRAMDATA%\Typora\pandoc\` so `.docx` export styling stays consistent across the fleet.

### Why do pasted images break when a document is moved to another machine?

Pasted images are copied into a relative `assets` folder beside the source file, so relocating the `.md` file alone severs the links. Keep the `assets` folder with the document when sharing, enable **Settings > Image > Prefer relative path** and archive the folder together, or set `imageInsertAction` to `upload` with a configured endpoint for intranet publishing.

### What causes PDF export to stall at the print stage?

The bundled print pipeline can hang when the default Windows printer is a virtual PDF driver. Switch the renderer to **Bundled** under **Settings > Export > PDF**, temporarily set the default printer to **Microsoft Print to PDF**, and retry with `--no-window` to capture the helper exit code. An exit code of `3` indicates the Pandoc helper needs reinstalling from `%PROGRAMDATA%\Typora\pandoc\`.

### Is the command-line interface suitable for scheduled or headless export jobs?

Yes. The `typora` binary exposes `--export`, `--output`, `--theme`, `--no-window` and `--safe` flags, and `--print-options` dumps resolved export settings as JSON for validation scripts. Exit codes distinguish invalid arguments, missing source files, helper failures and unwritable output paths, so scheduled tasks can branch on the result.

### How do I recover from a failed per-user update that leaves the app unable to start?

A partial update can leave `Typora.exe` in `%LOCALAPPDATA%\Typora` while the shortcut still targets the previous `Program Files` copy. Clear `%LOCALAPPDATA%\Typora\Cache\`, re-run the installer and choose **Repair**, confirm the shortcut target matches the path shown in **About**, and re-register the CLI from an elevated prompt if scripted exports continue to fail.

## Disclaimer

Typora Pro is provided as a documentation and workflow aid for Markdown-based authoring on Windows 10 and 11. The editor renders content inline as it is typed, and the bundled export pipeline converts open buffers to PDF, HTML and Word (`.docx`) using the Pandoc helper and reference template described in the Configuration section.

Export output is generated locally by the bundled helper and the Windows print pipeline; results depend on the active theme CSS, the resolved `pdfPageSize` and margin settings, and the reference template in `%PROGRAMDATA%\Typora\pandoc\`. Verify exported files against their source documents before distributing them to reviewers, and keep the `assets` folder alongside any `.md` file that uses relative image links.

Custom themes loaded from `%APPDATA%\Typora\themes\` are applied to both the editing surface and export runs. Themes that reference remote assets may not render identically in offline or managed environments; prefer self-contained CSS for fleet deployments.

The bundled Pandoc helper is an independent component with its own release cadence. Replacing it with a newer build is supported, but table styling and reference-template behavior fall back to defaults unless the bundled reference document is retained.

Users are responsible for confirming that content authored, rendered or exported with Typora Pro complies with their organization's licensing, confidentiality and records-retention policies. Telemetry is disabled by default and can be set explicitly in `conf.user.json` for managed images; crash data, when enabled, is anonymous.

Typora Pro is intended for legitimate document authoring, note-taking and research workflows. It is not designed, and should not be used, to bypass access controls, alter licensed content, or misrepresent the origin of exported documents. Administrators rolling out the application across desktops should validate export styling, theme behavior and CLI exit codes in a pilot group before broad deployment.

## License

Typora Pro is distributed under the MIT License, a permissive, OSI-approved license that grants unrestricted use, modification, and redistribution of the software in source and binary forms, subject to the conditions below. The license is business-friendly and imposes no field-of-use restrictions, making the build suitable for commercial deployment, internal tooling, and redistribution within larger workspaces.

Under the terms of the MIT License, you may:

- **Use** the software for any purpose, including commercial and enterprise environments.
- **Modify** the source to adapt rendering, export, or theming behavior to your workflow.
- **Distribute** original or modified copies, provided the copyright notice and permission notice are retained.
- **Sublicense** the software as part of a derivative work.

The license requires that the copyright notice and this permission notice be included in all copies or substantial portions of the software. The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use.

**Bundled components.** The Windows installer packages a Pandoc-based export helper, a KaTeX-compatible math renderer, and theme resources. Each bundled component retains its own upstream license, and the MIT terms of Typora Pro do not supersede or alter those terms. Review the license files shipped under `%PROGRAMDATA%\Typora\pandoc\` and the theme folder before redistributing the installer or an exported bundle.

**Attribution.** Redistributions of the installer or of modified builds must preserve the original copyright notice and this permission notice. Attribution in an **About** dialog or a `LICENSE` file beside the binary satisfies this requirement.

**No trademark grant.** The MIT License grants copyright permissions only. It does not grant rights to the Typora Pro name, logo, or other marks. Modified builds must not imply endorsement by the project maintainers.