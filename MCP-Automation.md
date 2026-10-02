# MCP and command-line automation

Implementation is in progress under [issue #53](https://github.com/Ding-Ding-Projects/BambuStudio/issues/53).
The current candidate is on `feature/mcp-integration`; default-branch integration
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
