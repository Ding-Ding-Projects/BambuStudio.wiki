## Verified repair and source handoff

Source repair: https://github.com/Ding-Ding-Projects/BambuStudio/commit/1933a1d31a91cd2dd36d7f4e904bbfc5c344b19a, verified on remote main with git ls-remote.

The md3-v234 Setup failed because a registered Visual Studio 2026 compiler was installed inside Squirrel's replaceable product directory. Bootstrap and PDF defaults now use a separate short compiler directory. The focused regression passed, rejected the deliberately restored old path at its exact assertion, and passed after restoration.

The affected local compiler was migrated through Microsoft's signed installer. Replacement registration, compiler presence and MSBuild startup were verified before supported removal of the old instance. Both operations exited 0. The unchanged released Setup then installed package 2.8.4857 successfully. The installed application stayed running with an isolated profile through an inspected capture. The owned hidden desktops were closed, while the repaired user installation remains installed.

Evidence: https://github.com/Ding-Ding-Projects/BambuStudio/tree/main/docs/evidence/installer-toolchain-separation

The released md3-v234 diagnostic passed interactive first run, shortcut control and silent startup: https://github.com/Ding-Ding-Projects/BambuStudio/actions/runs/38011919633.

The new source's automatic build remains queued: https://github.com/Ding-Ding-Projects/BambuStudio/actions/runs/38012796828. The existing-release installation repair is verified independently; no newly built installer or new-source runtime verdict is claimed.

## 已驗證修正及交接

修正已經喺 main 推送同核實。編譯工具唔再放喺 Squirrel 要替換嘅產品目錄入面；回歸檢查已驗證舊位置會失敗，新位置會通過。受影響嘅工具已經正式搬遷，同一個 md3-v234 安裝程式而家成功，應用程式持續運行。新源碼嘅自動構建仍然排隊，唔會將舊版本嘅安裝證據當成新构建驗證。