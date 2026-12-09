# Bambu Studio MD3

[[Print melody catalog|Print-Melody-Catalog]] lists 283 tunes across 18 print stages and shows how to apply or customize a season.

## Installer repair, 9 October 2026

Read [[Installer directory isolation|Installer-Directory-Isolation]] for the verified md3-v234 machine migration, recurrence regression, main source proof and pending automatic build.


## Integrated source and verified backup consolidation, 6 October 2026

All reviewed local source continuations are integrated in main. Only the primary working directory remains registered. The verified backup replacement preserves all 425,743 original file states in 643,453,708 bytes; the three superseded archives were removed after independent restoration proof, reducing archive-folder storage by 8,375,087,274 bytes (92.87%). Cloud quota propagation was not measured.

Read [[the exact closeout record|Closeout-2026-10-06]] and [issue 60](https://github.com/Ding-Ding-Projects/BambuStudio/issues/60) for unfinished acceptance, workflow evidence and the two retained directory remnants. The source handoff is pushed at `2f66e245a116f515ba8022db45a74e7d63bb58a8`. No native build, runtime, installer-execution or release acceptance is inferred from hosted workflow status.

粵語：來源已整合，只剩主工作目錄登記。425,743 個原始檔案狀態全部保留；替代備份同還原證據驗證後，三個舊備份已移除，目錄儲存量減少 92.87%。兩個目錄殘留及產品驗收限制由第 60 號議題繼續跟進。

## Historical delivery observation, 5 October 2026

MCP/CLI and the bounded desktop repairs are integrated in source main. Candidate `600b38a7d1955c694433a8f1b8c5aa39e35d36bc` completed production catalogue generation (7,991 entries) and offline documentation bundling; native GUI compile is ongoing. Release `md3-v228` and package `2.8.4814` remain pending. See [[the delivery record|Delivery-2026-10-05]] and [[the continuation|CLOSEOUT_PROMPT]] for receipts, the inherited failed type-stage attempt and deliberately skipped runtime/screenshots.

粵語：MCP/CLI 同限定桌面修正已整合入 source main。7,991 條目錄同離線文件打包完成，原生介面仲編譯緊；發佈同套件未有證據。詳細版本、失敗嘅類型步驟同未做嘅執行/截圖，請睇交付記錄。舊日期條目保留做歷史。

This fork's maintained delivery target is the native Windows build of Bambu Studio with its UI
rebuilt on Material Design 3. The production wxWidgets/C++ application consumes a single vendored
MD3 design system (`ui-md3/design-system/`, mirrored exactly by
`src/slic3r/GUI/Widgets/MD3Tokens.hpp`) for colors, typography, metrics, and component anatomy.
Upstream cross-platform releases remain available from
[Bambu Lab](https://github.com/bambulab/BambuStudio/releases/); macOS and Linux are outside this
fork's release gate.

The in-repository docs are canonical; this wiki is a distilled overview. Start at the
[documentation index](https://github.com/Ding-Ding-Projects/BambuStudio/tree/main/docs),
[README](https://github.com/Ding-Ding-Projects/BambuStudio/blob/main/README.md),
[ROADMAP](https://github.com/Ding-Ding-Projects/BambuStudio/blob/main/ROADMAP.md), and
[HANDOFF](https://github.com/Ding-Ding-Projects/BambuStudio/blob/main/HANDOFF.md).

## Historical dated records

The dated entries below retain their original release and acceptance context; their older installer/process descriptions are not the current delivery policy.

## The Pages site is now a tabbed application (2026-07-28)

The published site at <https://ding-ding-projects.github.io/BambuStudio/> was rebuilt from a single
scrolling landing page into a browser-style tabbed application: eight tabs with a pinnable,
draggable, groupable, searchable strip; English and Hong Kong Cantonese copy at five funny levels
per language on two independent sliders; a full ECMAScript regex builder behind every search bar; a
changelog viewer over every published release; non-blocking notifications; and a one-in-a-hundred
dim sum surprise. Its deploy is gated on 444 measured layout cases in a real headless browser.

- **[The Pages site](Pages-Site)** — tabs, language and tone, the regex builder, the changelog
  viewer, and the deploy gate.
- [Site documentation](https://github.com/Ding-Ding-Projects/BambuStudio/tree/master/docs/features/pages)
- [Captures of the live site](https://github.com/Ding-Ding-Projects/BambuStudio/tree/master/docs/screenshots/pages)

## Interactive visual showcase (2026-07-27)

The [GitHub Pages landing page](https://ding-ding-projects.github.io/BambuStudio/) and interactive
browser app now share eleven original, web-optimized visuals: a cinematic printer hero, one
purpose-built image for every app screen card, app Home artwork, recent-project thumbnails, and a
social preview. Essential labels and actions remain live localized HTML; the images are responsive,
lazy-loaded where appropriate, reduced-motion aware, and deployed as a sub-700-KiB WebP set.

- [Launch the interactive app](https://ding-ding-projects.github.io/BambuStudio/app/)
- [Visual showcase documentation](https://github.com/Ding-Ding-Projects/BambuStudio/blob/master/docs/features/design-system/generated-visual-showcase.md)
- [Showcase assets](https://github.com/Ding-Ding-Projects/BambuStudio/tree/master/ui-md3/assets/showcase)

## MD3 program state (2026-07-22)

- The token and typography layer is complete: theme colors and fonts across essentially the whole
  GUI tree (roughly 120 files over six migration waves) resolve through semantic MD3 tokens, with
  Roboto and Roboto Mono shipped as private application fonts. Contextual accent schemes follow the
  workspace: brand green for Prepare and general UI, purple for the G-code Preview, teal for
  Device. Functional data colors (filament swatches, G-code feature colors, 3D paint palettes) are
  deliberately preserved. See [[Design System|Design-System]].
- Structural component anatomy is driven by the element-by-element
  [MD3 parity register](https://github.com/Ding-Ding-Projects/BambuStudio/blob/master/docs/features/design-system/md3-parity-register.md),
  the canonical live tracker. After nine implementation waves it stands at **120 rows done, 4
  recorded deviations** (each documented with concrete evidence in the register), and **5 open
  rows** — the deep Prepare-sidebar rebuilds (printer identity card, bed field, filament
  info-rows, Process card, Objects card) — which a concurrent implementation wave is finishing.
- Landed anatomy highlights: the Material Symbols icon font and ImGui glyph atlas, the rebuilt
  shared widget kit, the `MD3Dialog` shell with the MessageDialog family and the raw-`wxMessageBox`
  sweep, the kit title bar, the Preferences NavRail with runtime density and accent-seed controls,
  the device camera HUD, temperature rows, print options, AMS reskin and farm card grid, the
  Preview timeline transport bar, the G-code Preview color-scheme legend (per-filament value columns
  aligned under their headers, and the change-times / cost summary lines spaced to the table's own
  row rhythm), and the glyph-to-GL-texture bridge for the 3D toolbar and gizmo
  rail. The legend anatomy is documented at
  [G-code preview ▸ toolpath legend](https://github.com/Ding-Ding-Projects/BambuStudio/blob/master/docs/features/gcode-preview/toolpath-legend.md).

## Installer overhaul and build-from-source

The NSIS installer is restyled to Material Design 3 (custom Welcome, language, install-source,
build-progress, and Finish pages, with the unavoidable Win32 deviations documented), and the
previously garbled Cantonese language page is fixed at the root (UTF-8 sources compiled with
`/INPUTCHARSET UTF8`). Alongside the default prebuilt install, an optional interactive **Build from
source** mode bootstraps a toolchain, clones the repository at the release tag, compiles it locally
with a bounded automated repair loop, and hands the payload to the same ownership, recovery, and
uninstall flow as the prebuilt path. It is never reachable in silent mode and never runs in CI; its
first end-to-end run on a real machine is still an open verification item. See
[[Build From Source|Build-From-Source]] and the canonical
[installer](https://github.com/Ding-Ding-Projects/BambuStudio/blob/master/docs/features/releases/windows-native-installer.md)
and
[build-from-source](https://github.com/Ding-Ding-Projects/BambuStudio/blob/master/docs/features/releases/windows-build-from-source.md)
docs.

## Language modes

The Windows UI provides three canonical fork modes: English (`en`), a curated Hong Kong Cantonese
preview (`yue_HK`), and a compact English + Cantonese bilingual preview (`bilingual_en_yue_HK`).
Missing Cantonese copy falls back to English; bilingual presentation is opt-in on migrated
surfaces; existing Bambu Studio locales remain available, and formal `zh_TW` is never relabeled as
Cantonese. The installer offers the same three choices (silent `/LANGMODE=` option) and hands the
selection to the app on first launch. Canonical:
[language-modes.md](https://github.com/Ding-Ding-Projects/BambuStudio/blob/master/docs/features/windows/language-modes.md).

## Native features added in this effort

- A resizable, bounded **Smart home** dialog for Home Assistant media, lights, and safe printer
  handover. Native clipping review caught and corrected 44-pixel-square text actions, with genuine
  720×760 and 520×480 captures and explicit performance limits
  ([[Smart Home and Home Assistant|Smart-Home]]).
- A native OpenGL model preview for the MakerWorld "Download and Open" flow
  ([doc](https://github.com/Ding-Ding-Projects/BambuStudio/blob/master/docs/features/model-preview/makerworld-opengl-preview.md)).
- A dockable Prepare sidebar (left/right/top/bottom, live re-dock from Preferences)
  ([doc](https://github.com/Ding-Ding-Projects/BambuStudio/blob/master/docs/features/prepare/dockable-sidebar.md)).
- App-local, Git-backed version history for `.3mf` projects (local to the device, never a `.git`
  beside the project, no retention policy yet).

## Wave 2026-07-24: search everywhere, config profiles & backup, Ctrl+F palette

- The complete screenshot matrix was re-captured from the current build, light **and** dark
  ([index](https://github.com/Ding-Ding-Projects/BambuStudio/blob/master/docs/screenshots/README.md)),
  and two light-mode Preview defects found by that pass were fixed (legend text legibility,
  narrow move-bar overlap).
- Search bars now cover Version history, the print-host upload queue, and config profiles; the
  Plater object search matches by filament colour (hex or name). Every search field carries the
  full regex builder, now with a tabbed **Reference** mini-documentation and an OpenCode helper
  ([doc](https://github.com/Ding-Ding-Projects/BambuStudio/blob/master/docs/features/windows/regex-builder.md)).
- **File > Config profiles & backup**: export the entire data directory (secrets included,
  slide-to-confirm gated), import on another PC as a new profile, unlimited profiles with
  one-click launch, per-profile local Git snapshot history
  ([doc](https://github.com/Ding-Ding-Projects/BambuStudio/blob/master/docs/features/workspace/config-profiles-backup.md)).
- **Ctrl+F command palette** over every menu command, navigation target and quick setting
  ([doc](https://github.com/Ding-Ding-Projects/BambuStudio/blob/master/docs/features/windows/command-palette.md)).

## Roadmap execution wave (2026-07-24, evening)

- MD3 dialog chrome (custom captions replacing native title bars on the owned dialogs) and an
  M3 motion system (reduced-motion aware fades and snap-backs)
  ([roadmap](https://github.com/Ding-Ding-Projects/BambuStudio/blob/master/ROADMAP.md)).
- Preferences auto-history: every settings change commits `BambuStudio.conf` into an isolated
  local Git repo, with a browser and safe restore
  ([doc](https://github.com/Ding-Ding-Projects/BambuStudio/blob/master/docs/features/workspace/preferences-history.md)).
- AI printer watch: opt-in, localhost-only Ollama summaries of the live camera view with
  failure diagnosis
  ([doc](https://github.com/Ding-Ding-Projects/BambuStudio/blob/master/docs/features/windows/ai-printer-watch.md)).
- The MD3 parity register stands at 128 done / 3 justified deviations / 0 open.

## Releases

Windows-only releases are published by the hosted pipeline as immutable, uniquely tagged GitHub
releases with an installer, SHA-256 checksum, and CycloneDX SBOM. The installer is currently
**unsigned** — verify the accompanying SHA-256 before running it. See [[Releases]] for the release
train, the immutable-release gate, the `TOKEN_GITHUB` publish path, and the manual `r56` fallback.

- [Latest release](https://github.com/Ding-Ding-Projects/BambuStudio/releases/latest)
- [All releases](https://github.com/Ding-Ding-Projects/BambuStudio/releases)
- [Source repository](https://github.com/Ding-Ding-Projects/BambuStudio)

Historical validation evidence from the pre-register phase (2026-07-20) is preserved on
[[Windows MD3 Rewrite|Windows-MD3-Rewrite]].

## Expanded directory request pending

After the original cleanup completed, the requested outcome expanded to leaving only the primary main working directory. Eighteen unfinished continuations remain committed, remotely preserved and archived. The pending choice is whether to retain their source branches while retiring backed-up directories, or complete and verify the features before integration. No further removal occurred. Source continuation: d547f15ab4fb16d5dfa305948f172be6b6264316.

粵語：原有安全清理完成後，要求擴大至只保留主目錄。十八份未完成功能已提交、推送及備份；下一步處理方式仍待決定，未再刪除目錄。
