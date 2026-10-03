# MCP and command-line automation

## Current verification, 2026-10-03 UTC

Production compilation and packaging passed in run
[37139881377](https://github.com/Ding-Ding-Projects/BambuStudio/actions/runs/37139881377)
at exact source `75770f71f59358514df9d5af42b38402e538116c`. Build job
`111252033608` completed successfully at `2026-10-03T18:13:49Z`, including
native compilation, Cantonese catalog, imported DLLs, Squirrel creation, package
validation and installer upload. This verifies the two-qualifier const repair
through the real production build. The complete workflow remains pending release
publication in its existing non-canceling serial queue.

Earlier run `37138948887` at `68dabac8f16b83065c0e58a05e687a0708f3ecde`
also completed its native build and packaging job and waits publication. Its
managed automation job passed 27/27 cases. No installed behavior is implied.
The first observation ended after 55 minutes; the later candidate observation
ended at `2026-10-03T18:15:45Z` with publication pending. Do not restart the same
bounded observation unchanged. Resume upon a terminal result or matching release.

At that verifier, hosted contracts `37139896660` passed nine Python cases,
four invalid-desktop cases, four invalid-executable cases, actual absence and
persistent lifecycle checks. Four exact CRLF source hashes were independently verified.
Authenticated diagnostic `37139898854` completed encrypted transport, but its driver
exited 2. Exact-thread opening, process equality, exit-code observation and handle
closure passed. `GetThreadDesktop` returned null with immediate native code 0;
the name query was not reached and no continuation was written. Four source hashes
and the 6,382-byte restricted log hash independently matched. Debugger stop,
owned-process cleanup and named-desktop closure were verified.

`STILL_ACTIVE` is contextual exit-code evidence at the initial debugger break,
not unconditional liveness proof. No failing initializer has been identified.
Further diagnosis of historical package `md3-v190` is held. The next runtime step
requires the current candidate's matching package and immutable release tag.

All product compilation, checks, packaging, installation, slicing and UI execution
remain on hosted Windows runners. New feature work is frozen. No physical printing
or transfer is included. Installed vocabulary, menus, animation, combined actions,
cancellation and the complete measured display matrix remain unverified.
`main` advanced independently to `0c967a55786c07ef639a2cbefbe922b619c157d3`.
A read-only comparison predicts three conflicts at the future integration:
`CLOSEOUT_PROMPT.md` and `src/slic3r/GUI/Widgets/MD3DialogChrome.cpp/.hpp`.
Preserve both the candidate's entrance motion ownership and main's caption title
following/SyncTitle. HANDOFF, README and ROADMAP also require factual reconciliation.
The eventual combined product requires its own hosted build and installed evidence,
including title changes across show/hide/reopen and stacked Plate Settings geometry.
See [integration readiness](https://github.com/Ding-Ding-Projects/BambuStudio/blob/667ae19a1d2447b9e9b1e33d612611ec8e52b747/docs/features/automation/integration-readiness.md).
No actual merge, final green-main result, archive or deletion is claimed.
The requested upstream update check fetched default master tip `da8b44ee34dd349f2ae0df3f1cbae366df482354` from `bambulab/BambuStudio`. Explicit ancestry checks succeeded against integration source `667ae19a1` and remote main `0c967a557`, with zero missing commits in both. No upstream product merge was needed.
Earlier sections below are historical.

Evidence source: [`63b003c2a9b511c9130132fbb768b7b26739149b`](https://github.com/Ding-Ding-Projects/BambuStudio/commit/63b003c2a9b511c9130132fbb768b7b26739149b).

## Verified priority update, 2026-10-03 UTC

The current priority is a green combined hosted result. New feature work is
frozen, including the unimplemented asynchronous STL and native page-content
composition proposals. The latest account reading reports 25% remaining;
start preservation-first closeout at 10% or less. No active goal is recorded.

Preserved integration source: 414e7d8139060bf4d64cf4d0644dcb7ddcb7cf63.
The matching combined build is run 37103221827, queued at the last observation.
Earlier combined runs 37103084994 and 37101358049 are also queued. No concrete
queue cause is exposed. Do not cancel existing runs or infer a quota cause.
Main remains ce883543177ef7df46fa5b798dcc5c7f3d2f8020.

Hosted temporal contracts passed: run 37102495898 has 18 distinct passing cases
at fa1cd3eb579e23ed7e5af01a0a6ab00a6ac47d13; run 37103221335 has 25 at
414e7d8139060bf4d64cf4d0644dcb7ddcb7cf63. Original case hashes, counts and all
three/five source hashes were checked against their exact CRLF checkout bytes.
The receipts below retain that representation explicitly. Neither run starts
the product, installs it, captures it or proves rendered motion.

Startup contract run 37102256371 passed at e50f5dac1074055e02be230bfdc5dd98d829e5e6.
The matching diagnostic 37102257995 completed transport successfully but its
driver exited 2. Two independent authenticated reviews verified all six source
hashes and the 6382-byte private log hash. Exact OS symbols and sls readback now
succeed. No g continuation or initializer exception was observed. The report
omits the individual ownership/timing stage that prevented acceptance. A bounded
fixed-stage/count/boolean diagnostic repair is in progress, preserving all
ownership predicates, strict symbols, containment and deadlines. The original
initialization error 1114 remains unresolved; no product fix is inferred.

Next: independently review that narrow diagnostic repair, preserve it, execute
its affected hosted contracts and one changed diagnostic, and follow existing
combined build verdicts. Installed vocabulary, actual cancellation, Slice and
Print/Send, context menus, temporal pixels, minimum geometry and the full measured
language/theme/DPI matrix remain unverified. No physical printing or transfer.
All product execution remains hosted-only. No archive, deletion, main integration
or final green-main claim has occurred.

Evidence: docs/features/automation/hosted-temporal-contracts-37102495898.json,
docs/features/automation/hosted-temporal-contracts-37103221335.json and
docs/features/automation/hosted-startup-creation-37102257995.json.

Earlier entries below are historical observations; this update supersedes their
queued-state and current-source statements.


Source preservation: `37369a60f3d870d934edf3ea25dbae9c4145b64c` verified on the integration branch.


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
## Display-scale verification status, 2026-10-03 UTC

Source `c685f7410cfa141fefabab5dd2e337277e78cf99` preserves the reviewed
selection-stage diagnostics on `feature/ui-integration`.
[Run 37087664020](https://github.com/Ding-Ding-Projects/BambuStudio/actions/runs/37087664020)
passed all five process-lifecycle cases in 9918 ms. Its three scale attempts
returned unavailable, while each verified termination and restoration to the
original 100% selection at 96 Settings DPI. No higher scale was established.

[Diagnostic run 37088002537](https://github.com/Ding-Ding-Projects/BambuStudio/actions/runs/37088002537)
separates input, observed combo expansion, option matching and DPI convergence.
Its terminal provisioning result is pending. Public receipts contain fixed
stages and bounded numeric or boolean observations, not native labels or paths.
The lifecycle job has passed; this does not establish successful scaling.

Native execution under the selected scale needs an additional reviewed hook.
Installation and bootstrap remain outside the display mutation, and runtime
must independently measure application-window DPI and prove owned teardown.
Genuine encrypted screenshots remain pending. Remote main is still
`ce883543177ef7df46fa5b798dcc5c7f3d2f8020`; no cleanup deletion has occurred.

五項程序生命週期檢查全部通過，但三個縮放比例仍然未能驗證。
還原至 100%／96 DPI 已確認；還原成功唔等於新比例成功。
新診斷會分清輸入、選單展開、選項配對同 DPI 收斂，程式畫面證據仍然待驗證。

## Measured scale and compilation repair, 2026-10-03 UTC

Standalone run [37088755758](https://github.com/Ding-Ding-Projects/BambuStudio/actions/runs/37088755758)
passed its 125% job: Settings measured 120 DPI, restored to 100%/96 DPI, and every
contained child terminated. The overall run failed because 150% and 200% found
no matching option after expansion. Only 100% and 125% were observed. This is
Settings evidence, not application rendering evidence. A read-only monitor-mode
probe is under review before any further higher-scale attempt.

Combined build [37085334409](https://github.com/Ding-Ding-Projects/BambuStudio/actions/runs/37085334409)
failed because AutomationBridge.cpp used an incomplete wxGLCanvas type. The
independently reviewed header fix is preserved through f8de85ce237b127adb7bc6d033696e6afbf6adbf.
Build 37088514258 is compiling that repair. Build 37088918536 targets
f2f29fd4e81ea119e5557d20766f13132bbe2c83 and includes the optional contained native
runtime adapter. Both remain unverified at this record. No current combined
package or installed UI result is claimed.

### 廣東話

125% 獨立驗證已量到 120 DPI，並還原至 100%／96 DPI，所有受控子程序亦已退出。
150% 同 200% 展開選單後仍然搵唔到對應選項，所以整體執行失敗，未可以當高 DPI
矩陣完成。唯讀螢幕模式探測仍在審核，唔會靠重試同一個缺失選項扮有進展。
合併編譯因 wxGLCanvas 型別未完整定義而失敗，所需標頭修正已保存；新編譯仍在進行。
目前冇聲稱合併安裝包、實際介面、打印機或清理工作已完成。

## Read-only capability and bounded diagnosis, 2026-10-03 UTC

Read-only run 37089435143 passed: one active 1024x768 display exposes 13
supported modes up to 1920x1080. Supported modes do not establish available
scale options. Resolution-enabled attempts 37090148387 and 37090623816 failed
before mutation at capture_original_resolution. Their receipts prove termination,
not successful provisioning.

Source 22be586200b2bfdd85bf460d8fece54ad0d64d5c preserves two independently
reviewed diagnostic changes distinguishing absent enumeration results from
returned buffer/header values. Run 37091086128 uses only 125% to diagnose the
shared pre-input path. Mode acceptance, recovery and process containment remain
strict. Full scale coverage and real application pixels remain unverified.

The interactive minimum-resize implementation is source-reviewed but cannot
fit its required starting frame on the current 1024-pixel display. It requires
proven resolution provisioning and a separately reviewed runtime combination.
No product run, physical printer command or cleanup is claimed by this update.

### 廣東話

唯讀探測確認一個 1024x768 螢幕，同 13 個最高至 1920x1080 嘅支援模式。
支援解像度唔代表高縮放選項已經出現。兩次設定嘗試都喺改動之前停低；
新診斷分清枚舉冇結果同回傳標頭數值，只跑一次 125% 共用路徑。
最小視窗拖曳已有源碼審核，但目前桌面放唔落起始視窗，實際畫面仍待驗證。

## Measured restoration and remaining runtime evidence, 2026-10-03 UTC

Run 37091384649 passed at 7bd7420c7972aa186d246c76c93265600d8cd2ee:
1920x1080 and 125%/120 DPI were measured, then 1024x768 and 100%/96 DPI
were restored. Both contained process trees terminated. These are Settings
measurements, not application rendering evidence.

Run 37091873727 passed nine focused lifecycle and input-recovery contracts
in 12288 ms at 85ca11b4f865f4a9d01e584426a3d958cca8919b. The restricted
minimum-resize route still requires a matching package and installed interaction.

Runs 37088514258 and 37088918536 compiled and packaged successfully, but their
publication jobs were canceled by the previous single-pending concurrency rule.
Their uploaded packages remain preserved. Reviewed repair 072c51cc7040c1d5d04ea875a6142ae6cb41f250
sets the bounded pending queue to 100 without canceling the running job.
Historical workflow reruns retain the old rule. This repair is not retroactive.

The 150% attempt 37091590432 stopped before input at validate_foreground;
the 200% attempt 37091591864 found no matching option after expansion. Both
restored the original display. Diagnostic run 37092218449 at
76016d76f0c7dcaaa3392a5e49a80179e69e1ac8 also stopped at match_option and
restored the display, but both encrypted-capture phases returned unavailable.
No encrypted images were produced, so no pixel review can be claimed.

Main remains ce883543177ef7df46fa5b798dcc5c7f3d2f8020. Installed menus,
personal-vocabulary persistence, cancellation and combined actions remain
unverified for the combined candidate. No physical printer action or cleanup
was performed. All product execution remains on hosted Windows runners.

### 廣東話

獨立設定驗證已量到 1920x1080、125% 同 120 DPI，亦成功還原原有設定。
九項程序同輸入復原測試通過，但唔代表產品介面已驗證。
兩個舊版本已編譯同封裝，發布排隊卻被舊有規則取消；安裝包仍然保留。
新版已加入有上限嘅發布隊列，舊執行唔會自動獲得修正。
200% 診斷冇產生加密圖片，所以畫面、其餘縮放、最小視窗同產品流程仍未完成。
未執行實體打印、傳送或刪除工作。

## Current evidence, 2026-10-03 04:02 UTC

Run 37094628859 passed 11/11 focused contracts in 13615 ms at
b282a05c14c54c8063f31f38b2605bbd8b9206b6. This includes actual nested source
identity lookup and strict optional offscreen-rectangle handling. Settings was
untouched and process cleanup verified. These checks do not prove product pixels.

Diagnostic run 37094061673 produced two authenticated encrypted captures.
Two independent reviews inspected both genuine images: the expanded selector
contains complete 100% and 125% rows, with no clipped third row or menu scrollbar.
This page cannot currently supply 150% or 200%; it does not prove those values
are unsupported on every hosted session. The images contain visible account
information and remain private. No unredacted image is published here.

Published release md3-v190 resolves to 35d1074faea221fa4f289f1db1e0ee428a90d701.
Its five required assets are uploaded. Hosted installed verification is now
running: MCP 37094960913, vocabulary 37094962319, cancellation 37094963874.
Results remain pending. Minimum resizing requires a newer matching package.
Main integration, final combined verification and archival cleanup remain open.

### 廣東話

十一項聚焦驗證全部通過，耗時 13615 毫秒，冇改設定，程序清理已確認。
兩位獨立審核者檢視咗兩張真實加密圖片：展開選單完整顯示 100% 同 125%，
冇第三行被切走或選單捲軸。呢個畫面暫時冇 150% 或 200%，唔代表所有託管
環境都唔支援。圖片含帳戶資料，原圖只作私人證據，唔會公開。
md3-v190 已有五個發布檔案；MCP、詞彙同取消流程開始託管安裝驗證，結果未定。
最小視窗仍等新版封裝，main 合併、最終驗證同備份清理未完成。

## Latest diagnostic state, 2026-10-03 UTC

Preservation source is 91dc1720bb4a795868c2d02655dae771d6842d49 on
feature/ui-integration. Main remains ce883543177ef7df46fa5b798dcc5c7f3d2f8020.
No final integration or deletion is complete.

Cancellation contract run 37095515540 passed 18 cases, including a deliberate
production epoch mutation. Display run 37095764151 passed 13 lifecycle cases
in 14127 ms, then failed 200% selection. Two independent genuine image reviews
confirmed complete 100%, 125%, 150% and 175% rows after an acknowledged page
round trip. The original resolution and 96 DPI were restored. Images contain
account identity and remain private. Product DPI is not established.

The three installed v190 flows stopped before interaction. Startup-only run
37095786787, independently bound to product and verifier identities, confirms
natural exit 4294967295 (0xFFFFFFFF) and empty stdout/stderr. Cause remains
unknown. Reviewed bounded isolated native-log collection is now running in
37096346917; no product acceptance can result from diagnostic completion.

Targeted 150% run 37096062899 is pending. A single changed 200% diagnostic,
37096376814, uses the previously observed 1600x1200 mode; availability is not
predicted. Native minimum sizing remains restricted to 1920x1080.
The one-hour observation window for build 37092713387 ended with publication
pending after successful build/package jobs; its final verdict is unverified.

### 廣東話

取消證據十八項檢查通過，顯示生命週期十三項亦通過，但 200% 配置未成功。
兩位審核者確認真實選單完整顯示 100%、125%、150% 同 175%，原有設定已還原。
圖片含帳戶資料，唔會公開，亦唔代表產品 DPI 已驗證。
安裝程序自行以 0xFFFFFFFF 退出，串流冇字，原因未明；有上限嘅加密日誌
診斷正在進行。150% 同較高模式嘅 200% 診斷仍待結果，main 同清理未完成。

## Verified higher-scale provisioning and bounded launcher diagnosis

Preservation source b7520ce380cb5edeb14b57e5b99fd467cef998da includes exact
receipts for150%/144 DPI at1920x1080 (37096062899) and200%/192 DPI at1600x1200
(37096376814). Lifecycle13/13 and14/14 passed. Both restored original1024x768,
100%/96 DPI and terminated their contained processes with no recovery uncertainty.
Two independent reviewers inspected genuine preselection images; the originals
contain account identity and remain private. Product rendering is not verified.

Diagnostic37096825183 uses independently bound verifierfb4ceb829 and fixed
productmd3-v190 to collect an existing launcher trace from child-only isolated
TEMP/TMP, encrypted and capped at64KiB after verified teardown. It failed with
LoadLibraryExW(BambuStudio.dll) error1114 after Mesa loaded. Independent
authentication and source review confirmed the pre-entry-point boundary. The
failing initializer remains unidentified; bounded from-creation debugger
observation is being implemented. Evidence is preserved at96c73d458.
Previous diagnostic37096346917 showed natural exit0xFFFFFFFF, empty streams and
no profile log folder. No particular loader cause has been established.

Source geometry at192 DPI gives1520x980 outer minimum, while the initial logical
1200x800 frame requests2400x1600. A bounded actual-minimum observation is being
implemented; a1200x800 physical client cannot substitute for valid minimum proof.
Main integration, full rendered matrix and cleanup remain incomplete.

### 廣東話

150%同200%已分別實測144同192 DPI，原有解像度同96 DPI亦已還原。
兩位審核者核對真實選擇前圖片，原圖含帳戶資料所以唔公開，亦唔當產品證據。
新診斷只收集獨立暫存目錄嘅加密啟動器線索，原因仍未明。200%最小外框
係1520x980，下一步量度真實最小框，唔用程式縮細嘅畫面充當驗證。

## Focused verification update, 2026-10-03 UTC

Source candidate `fe20b56379b0af533be629747f7d710ba24f00d3` is preserved on
`feature/ui-integration`; main remains `ce883543177ef7df46fa5b798dcc5c7f3d2f8020`.
Hosted runs 37097667386 and 37097668663 passed nine minimum-observation and
fourteen lifecycle cases at `e23e708d694b2d843f759d9eb828930806afa001`.
Run 37097740908 passed seven Python and four actual desktop-rejection checks
at `23cf74f62ace65b6529e250f64bfeea037db7ba2`. No product was started by those
contract runs; they do not prove rendered behavior. Exact receipts are in
`docs/features/automation/hosted-focused-contracts-20261003.json` in the source branch.

The from-creation diagnostic [37098366121](https://github.com/Ding-Ding-Projects/BambuStudio/actions/runs/37098366121)
is running against immutable md3-v190 to identify the initializer behind native
error 1114. The vocabulary-only [37098551711](https://github.com/Ding-Ding-Projects/BambuStudio/actions/runs/37098551711)
is queued at fe20b5637. Malformed/schema preservation and actual original getter
observations passed two independent source reviews; compilation, live controls
and the 28 genuine captures remain pending. No physical printing or transfer
is authorized. No main acceptance, final matrix, archive or deletion is claimed.

### Subsequent exact results

Vocabulary run 37098551711 passed all nine cases in 0.656 seconds at fe20b5637,
including the deliberate removed-comparison regression. Product execution and
painted wording remain unverified. Source receipt: `hosted-vocabulary-contract-37098551711.json`.

Startup run 37098366121 failed because desktop closure could not be verified,
although worker-tree termination was verified. Evidence was withheld. The
wrapper's nonzero-exit requirement contradicted the pinned CLI's JSON response
semantics, and separate one-shot processes could not retain one desktop handle.
A bounded persistent MCP holder is under implementation and independent review.
No loader output was accepted, and the product initializer remains unidentified.
Source receipt: `hosted-startup-creation-37098366121.json`. Both records and the
continuation are preserved at `ad5a76a361573462f4aeccfd3e90bd3f10aca81b`.

## Whole-interface motion continuation, 2026-10-03 UTC

Source preservation is verified at `05240c9b48a9459d5fc346a8ceb7baf69d0ef089` on
`feature/ui-integration`. Shared motion policy and lifetime foundation c309da8a,
assembly Export search and canvas regex parity have independent source reviews.
Whole-interface motion, actual menu interaction and rendered behavior remain incomplete.
Controls/tabs, notifications/progress and transient entrances are being extended.
Reduced motion, immediate cancellation and interruptible owner-safe transitions
remain requirements on every affected surface.

Run 37099135961 failed after nine Python cases and four desktop rejections,
before product launch. The actual absence contract failed without retained child
exit/stage evidence. A working-directory mismatch is unproved. Reviewed repair
398dffea binds absolute helper paths and retains safe numeric classifications.
Changed hosted runs 37100209956 and 37100211528 target ea1464255; results remain
pending. No final integrated-main verdict or current product capture exists.
All product execution remains hosted-only; no physical printing or transfer.

## Persistent lifecycle result and motion source, 2026-10-03 UTC

Diagnostic contract run37100483720 passed at f99dc5782: nine Python cases,
four invalid-desktop checks, four invalid-executable forms, actual absence,
persistent create/list/close and verified zero-exit contained termination.
It did not start the product. The runner exposed two Python command matches;
the prior failed executable argument remains unobserved. Actual from-creation
run37100674583 retained partial encrypted output; its original matching key was unavailable.

Reviewed menu and selection feedback are integrated at7f63c689e, with root
records preserved atd5f84324e. Real wx motion fixture run37100814236 passed
at a266dbbf5: fourteen runtime cases and 95 assertions; the compiled Stop mutation
failed specifically at explicit_stop, with one completed case and 22 assertions.
It injects preference acquisition and does not verify saved settings, OS APIs
or product pixels. Additional reachable control and disclosure motion is in
progress. An independently confirmed native-menu filter text-contrast regression
has a source repair awaiting review; it is not yet a rendered fix.

## Authenticated diagnosis and remaining motion, 2026-10-03 UTC

Integration source c7aefb4b8 includes reviewed choice/disclosure motion, menu
contrast preservation and catalog metadata repair. Records are preserved at
f7f86904cad4e7e17fa7fe41e66f5f511ecf8da6. Native run37101358501 and package
run37101358049 target c7aefb4b8; their final results remain pending.

Run37101357236 opened through the authenticated version-3 reader. Two independent
reviews establish missing matching OS symbols for NtGlobalFlag in nt!_PEB.
The debugger emitted initial target identity but never obtained sls readback;
no g command was sent. Exit2 follows the bounded acknowledgement wait. No
product initializer or rendered success is established. Both process termination
and desktop closure were verified. A bounded matching-symbol repair is active.

Page-content transitions, canvas tooltips, canvas hover/filter decoration and
assembly-export frame entrance remain incomplete. New root/nested builder
scopes and temporal capture helper have source candidates under independent
review, without installed interaction proof. PrintWindow images cannot be
assumed to prove compositor-alpha transitions. No main integration or deletion.
