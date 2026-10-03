# MCP and command-line automation

Implementation is in progress under [issue #53](https://github.com/Ding-Ding-Projects/BambuStudio/issues/53).
The current combined candidate is on `feature/ui-integration`; default-branch integration
and packaged runtime verification are pending.

The companion provides standard-input/output MCP, authenticated Streamable HTTP
at `/mcp`, and a JSON CLI backed by one command service. Its 20 typed tools cover
capability discovery, running instances, projects, model import, presets,
settings, native or headless slicing, archive export, printer control and jobs.

Native access is disabled unless `BAMBU_AUTOMATION=1` and explicit
`BAMBU_AUTOMATION_ROOTS` are configured before launch. The pipe is restricted to
the current Windows user. File operations remain inside configured roots.
HTTP requires bearer authentication, Host/Origin validation and HTTPS for
non-loopback listeners. Credentials are supplied through protected files or
standard input, never command-line values.

Printer start is an explicit operation using the application's existing task
manager. Durable request IDs prevent automatic replay after uncertain delivery.
The currently supported mapping is one verified nozzle and one external-spool
filament. AMS and dual-nozzle starts are explicitly rejected. Physical printer
behavior has not been verified by this task.

All compilation, tests, installation and runtime execution for this task occur
on GitHub-hosted Windows runners. Hosted protocol fixtures do not substitute for
native runtime or physical printer evidence.

Read the candidate's [full setup and operation contract](https://github.com/Ding-Ding-Projects/BambuStudio/blob/feature/mcp-integration/automation/README.md)
and [progress discussion](https://github.com/Ding-Ding-Projects/BambuStudio/discussions/54)
for exact candidate identities and verification results.

## 廣東話

MCP 同命令列共用同一套操作服務，原生控制要明確啟用，而且檔案只可以喺指定工作目錄內讀寫。
HTTP 必須認證；非本機連線亦必須用 HTTPS。列印要求有持久識別碼，遇到不確定提交結果唔會自行重印。
目前只支援已核實單噴嘴配單一外置線材，AMS 同雙噴嘴未支援。實體打印機未經本次工作驗證。
編譯、測試、安裝同執行全部喺託管機進行，未通過嘅步驟唔會當完成。

## Hosted verification checkpoint

Candidate `65dc4577fb29f2d00fd525a1de11e370784c5b3e` passed all 24 managed checks in [run 37045639569](https://github.com/Ding-Ding-Projects/BambuStudio/actions/runs/37045639569), with zero failed or skipped checks. Native compilation, payload validation, companion staging, Squirrel creation, and package validation passed in job `110966508477`. Release job `110986759894` remained in progress at its one-hour observation boundary. Installed-runtime verification remains incomplete. The run was not canceled.

## Current combined verification, 2026-10-02

The MCP baseline ce61d22e390e4bf69938730434f1e494fa34f7a9 passed 27 managed
checks and was published as md3-v187 by run 37054493889. Installed attempt
37084928659 validated and installed that package, then failed before MCP
interaction on a fixture lookup. The path correction is now included in the
combined candidate; it needs a newly built package for runtime verification.

Combined source 6bc6656efc001fdf27d2ea22e7a64824bd80a1c5 passed both jobs in
[focused run 37085341046](https://github.com/Ding-Ding-Projects/BambuStudio/actions/runs/37085341046):
16 language cases/199 assertions, three vocabulary cases/45 assertions, four
archive cases/103 assertions, sequential/concurrent vocabulary persistence,
seven cancellation observation tests and three fixture path tests, alongside
the canvas, preview, source and slicing contracts. These are not rendered UI
or physical-printer results.

The preserved source at 9be2b964f7f21adce0c45d610b0d813576f4c258 includes
independently reviewed hosted display discovery and measured-minimum viewport
support. First discovery run 37085520686 returned
settings_window_missing_or_ambiguous with verified worker exit and no display
mutation. Higher DPI, genuine menu/vocabulary/cancellation captures and final
main-branch verification remain pending. No cleanup deletion has occurred.

### 廣東話

MCP 基線已有 27 項檢查通過同安裝包；安裝驗證成功後，互動前遇到模型路徑問題，
修正已加入合併候選版本。合併版本嘅指定原生檢查全部通過，但唔代表畫面或打印機
已驗證。顯示探索首次搵唔到唯一頂層設定視窗，程序退出已核實，冇改顯示設定。
高 DPI、選單、詞彙、取消操作真實畫面同 main 最終結果仍待驗證，未刪除任何工作。