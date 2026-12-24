# Repository instructions

**每次接單先讀**　[共用分工、技能前查與本案對照](MODULAR_WORKFLOW.md#skill-check) · [最新交接](HANDOFF.md)。進入部門先查技能並記錄選用決定，再製作或複核。小修和返工同樣適用。

**開新任務第一步：先讀共用技能庫（2026-12-24 使用者指示）**　技能與學習筆記集中在 [skill-library](https://github.com/littlebow11549/skill-library)。每個新任務動手前，先讀它的[守則](https://github.com/littlebow11549/skill-library/blob/main/README.md)與[本專案查表](https://github.com/littlebow11549/skill-library/blob/main/projects/populove.md)，選出這次要調用的技能。新設計（頁面、元件、活動、換主題、改版、動效、美術）填「設計調用紀錄」，寫明採用、不用的原因與驗證方式，沒有紀錄不得開始製作，總監與品質複核收件時退回；其他任務寫一行查詢結果。新學到的方法、筆記與技能，同一輪歸檔到技能庫，不留在本 repo。本機沒有時執行 `git clone --depth 1 https://github.com/littlebow11549/skill-library ../skill-library`，已有就先 `git -C ../skill-library pull --ff-only`；讀不到就在紀錄寫明。技能庫不改變本 repo 的規則、鎖定規格與發布授權。

**派工鐵則（2026-12-14）**　中央核心 → 總監 → 既有主責部門 → 部門內工作分支 → 承辦代理。新增需求與臨時代理一律歸入既有部門。依 [共同工單](MODULAR_WORKFLOW.md#skill-check) 記錄總監指派、部門、工作分支及承辦，缺項退回。交件須經部門自檢、總監審核、獨立 QA、中央驗收。每次向使用者回報，逐項列出任務名稱、十格進度條、百分比、已完成數／總數與目前工作或卡點。未通過全項驗收不得報 100%。舊文件派工順序與此牴觸時，以本條為準。

Read and follow `MODULAR_WORKFLOW.md` (shared modular workflow for all of this user's repositories: central producer, module departments, director review, independent QA, gates, handoff) and `CLAUDE.md` before changing this repository. Communicate with the user in Traditional Chinese.
