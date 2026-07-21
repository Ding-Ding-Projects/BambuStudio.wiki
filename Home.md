# Bambu Studio MD3

This fork carries partial native Windows UI modernization informed by Material Design 3. It is not
a completed or faithful MD3 rewrite.

## Current verification

Local Release install and full-display compositor smoke validation were completed on 2026-07-20 for
branch [`codex/build-and-test-lowlevel-mcp`](https://github.com/Ding-Ding-Projects/BambuStudio/tree/codex/build-and-test-lowlevel-mcp), commit
[`3b00dc6aa`](https://github.com/Ding-Ding-Projects/BambuStudio/commit/3b00dc6aaa2da82e724e4d4d44281813e1071787).
The repair CI run is [29806330072](https://github.com/Ding-Ding-Projects/BambuStudio/actions/runs/29806330072);
check its final result before treating this as a published release.

- [Windows UI modernization evidence](Windows-MD3-Rewrite)
- [Source repository](https://github.com/Ding-Ding-Projects/BambuStudio)
- [Releases](https://github.com/Ding-Ding-Projects/BambuStudio/releases)
- [In-repository documentation](https://github.com/Ding-Ding-Projects/BambuStudio/tree/master/docs)

The Windows installer is unsigned. Verify its accompanying SHA-256 before running it.
