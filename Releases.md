# Releases

## Current delivery, 5 October 2026

Candidate `600b38a7d1955c694433a8f1b8c5aa39e35d36bc` has completed production Cantonese catalogue generation (7,991 entries) and offline docs bundling. Native GUI compilation remains ongoing. Intended non-draft release `md3-v228` and unsigned Squirrel package `2.8.4814` remain pending source-target and downloadable-asset proof. No new release success or runtime acceptance is claimed. The inherited DeviceWeb type stage attempted once and failed before bundling; no verification suite was deliberately launched and no passing type-check, installer-execution or screenshot result exists for this pass.

The delivery uses the existing unsigned Squirrel format, not the historical NSIS process below. Source documents are on `main`: [handoff](https://github.com/Ding-Ding-Projects/BambuStudio/blob/main/HANDOFF.md), [release category](https://github.com/Ding-Ding-Projects/BambuStudio/blob/main/docs/features/releases/README.md) and [package version](https://github.com/Ding-Ding-Projects/BambuStudio/blob/main/docs/integration/delivery-package-version.md). See [[exact source receipts and limits|Delivery-2026-10-05]].

粵語：正式目錄 7,991 條同離線文件打包完成，原生介面仍然編譯緊。`md3-v228` 同 `2.8.4814` 仲等版本同下載附件證據，唔會先報成功。沿用嘅類型步驟試過一次但失敗；冇刻意啟動驗證套件，亦冇安裝操作或截圖。今次用 unsigned Squirrel，下面 NSIS 同舊發佈流程只係歷史。

## Historical release and process records

The following records retain their original dates, source revisions and release policies. Statements such as latest, current master and acceptance gates below describe that historical period, not the current delivery pass.

> [!NOTE]
> **Verified release, 2026-09-26:** The repository's `main` branch contains the
> Preferences tab API repair, Command Palette syntax repair, and preset export
> image fallback at `6733303f5debe32cda0eaf90b192a92899dd5984`.
> A local Windows Release build linked successfully, and the rebuilt application
> opened Preferences and switched from Appearance to General on a hidden desktop.
> [Issue #38](https://github.com/Ding-Ding-Projects/BambuStudio/issues/38)
> includes genuine before/after images and build hashes. The
> [hosted build and release run](https://github.com/Ding-Ding-Projects/BambuStudio/actions/runs/36211209124)
> completed successfully and published the latest, non-draft, immutable
> [md3-v119 release](https://github.com/Ding-Ding-Projects/BambuStudio/releases/tag/md3-v119)
> from that exact commit. All five release assets were downloaded and their
> sizes and SHA-256 hashes matched GitHub's asset metadata; the unsigned
> `Setup.exe` checksum matched its sidecar. Older process notes below are
> historical and may describe a previous branch or release policy.

> **2026-07-24 pipeline repair:** the push trigger is now **branches-only** and the release job
> refuses tag refs — a bare `push: {}` also matched the tags the release job itself created, which
> produced an unbounded loop of mis-titled echo releases (since purged; tags preserved). The
> Windows app build now runs under **Ninja + sccache** (`SLIC3R_MSVC_PDB=OFF` on CI) for
> warm-cache speed, superseded same-branch builds are cancelled in progress, and installers ship a
> hash-pinned **Mesa llvmpipe software-GL fallback** so the app launches on machines without
> OpenGL 2.0 (see
> [software-gl-fallback](https://github.com/Ding-Ding-Projects/BambuStudio/blob/master/docs/features/windows/software-gl-fallback.md)).
> Full details in [Discussion #2](https://github.com/Ding-Ding-Projects/BambuStudio/discussions/2).

Canonical documentation:
[Windows CI and release supply chain](https://github.com/Ding-Ding-Projects/BambuStudio/blob/master/docs/features/releases/windows-release-supply-chain.md),
the [releases category index](https://github.com/Ding-Ding-Projects/BambuStudio/blob/master/docs/features/releases/README.md),
and the current CI state in
[HANDOFF.md](https://github.com/Ding-Ding-Projects/BambuStudio/blob/master/HANDOFF.md). This fork
publishes a **Windows installer only**; automatic WinGet and Homebrew publication is gated to the
upstream `bambulab/BambuStudio` repository.

## Release train

`.github/workflows/build_all.yml` is the acceptance and publication workflow. Every code-bearing
push to `master` (or manual dispatch) that passes the Windows acceptance gates publishes exactly
one uniquely tagged, non-draft GitHub release; tags embed the application version and the workflow
run number (`md3-windows-v02.08.01.55-rNN`), so reruns converge on the same tag instead of
duplicating releases. Markdown-only pushes and deleted refs skip build and release, which lets
documentation land without recursively minting another release. Release jobs are serialized, and
only an artifact built from the current `master` tip may become **latest** — superseded master and
non-default-ref builds are published non-latest.

Acceptance gates before the release job may start include: DeviceWeb build/type-check with pinned
Node/pnpm and a high-severity audit gate; PowerShell/JSON/JavaScript parsing and fixture tests; the
production native Release build and install; `libnest2d_tests` and `language_mode_tests` via CTest;
native launch captures (light English, dark Cantonese, light bilingual) on the disposable runner;
CycloneDX SBOM generation from the exact installed payload; the NSIS installer build with 7-Zip
archive validation; and the install/upgrade/recovery/uninstall/reparse-guard matrix.

Each published release carries exactly three assets:

- `BambuStudioMD3-Setup.exe` (unsigned; a per-user install, no admin elevation)
- `BambuStudioMD3-Setup.exe.sha256`
- `BambuStudioMD3.cdx.json` (CycloneDX 1.6 per-file inventory of the installed payload)

The release job also creates GitHub build-provenance and SBOM attestations for the installer
(`actions/attest`), binding the installer digest to the repository's Actions identity. Neither the
checksum nor the attestations are an Authenticode signature; a trusted Windows signing identity
remains external work. **Verify the SHA-256 sidecar before running the installer.**

The train shipped through this gate during the register waves: the first fully green publish run
(`29877040307`, head `ec631dfb2`) published `md3-windows-v02.08.01.55-r37`, and subsequent waves
published further releases through `r53` and beyond, with superseded master builds marked
non-latest.

## Immutable releases

The release job requires the repository immutable-release setting (the probe tolerates HTTP 403
and relies on post-publish immutability verification). Publication is draft-to-immutable: the job
creates a draft with all three assets, verifies target commit, names, sizes, and GitHub SHA-256
digests against the local candidate, resolves latest status, and only then publishes. Once
published, the tag and assets cannot be altered. On error while still a draft, the job deletes the
draft and its temporary tag; if state is ambiguous it fails safe and preserves the release for
inspection. A retry validates and reuses a same-commit immutable publication and never attempts to
mutate a published immutable release. Remote Actions are pinned to reviewed 40-character commit
SHAs.

## TOKEN_GITHUB publish path

An org-side restriction began returning HTTP 403 on release creation with the default workflow
token. The publish step now authenticates with the `TOKEN_GITHUB` owner PAT, falling back to the
workflow token where the secret is absent (`GH_TOKEN: secrets.TOKEN_GITHUB || github.token`,
commit `fc7257366`). The workflow default remains read-only repository access; only the release
job receives `contents/id-token/attestations/artifact-metadata: write`, and checkout does not
persist credentials.

## Manual r56 fallback

During the 403 incident, release
[`md3-windows-v02.08.01.55-r56`](https://github.com/Ding-Ding-Projects/BambuStudio/releases/tag/md3-windows-v02.08.01.55-r56)
was published manually from the run's build artifacts rather than by the workflow's publish job. It
is currently the **latest** release; the adjacent workflow-published `r57` is marked as a
superseded master build. Subsequent runs use the `TOKEN_GITHUB` path above.

## Verifying a download

1. Download the installer and its `.sha256` sidecar from the release page and compare digests
   (for example `Get-FileHash BambuStudioMD3-Setup.exe -Algorithm SHA256` on Windows).
2. Optionally verify the GitHub attestations with the `gh attestation verify` command against this
   repository, as described in the canonical supply-chain document.
3. Remember the installer is unsigned: SmartScreen warnings are expected, and the checksum plus
   attestations stand in for — but do not replace — Authenticode.

## Dependency security alerts

On 2026-09-29 the 17 open Dependabot alerts that every push reported were triaged in
[issue #47](https://github.com/Ding-Ding-Projects/BambuStudio/issues/47). None of the flagged
packages ships in the Windows installer or on the GitHub Pages site: all of them are build, lint or
test tools of the device page (`src/slic3r/GUI/DeviceWeb/device_page`) or of the `tests/web-e2e`
harness, and none of their vulnerable code paths is reachable from outside the build machine.

- Three security pins in the device page's `pnpm.overrides` held versions inside an advisory range
  and were raised one patch release each: `js-yaml` 4.3.2, `nanoid` 3.3.18 and `undici` 7.29.1. The
  built page is byte-identical before and after.
- All 17 alerts are dismissed, each with its reason on the alert: 13 as "vulnerable code is not
  used" and 4 as "inaccurate" because the lockfile on `main` no longer holds the flagged version.
- The repository's dependency graph reports disabled, so Dependabot does not rescan pushes. Check
  the lockfile versions directly before trusting the alert list.

The triage method and the full decision table are in
[Dependency security alerts](https://github.com/Ding-Ding-Projects/BambuStudio/blob/main/docs/features/releases/dependency-security-alerts.md).
