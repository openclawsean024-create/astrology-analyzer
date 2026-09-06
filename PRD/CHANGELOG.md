# Changelog · astrology-analyzer PRD

所有 PRD / SPEC 變更記錄於此。最新在上。

---

## [v3.0.2] · 2026-09-07 · fleet-upgrade

### Added（新增）
- §A 部署契約（Fleet 規格，8 個子節）
  - §A.1 部署目標表（Pages 主, Vercel 留白）
  - §A.2 2 個靜態入口檔案清單（index.html redirect + dashboard.html）
  - §A.3 連結檢查結果表（0 失效）
  - §A.4 GHA Workflow 觸發說明
  - §A.5 環境變數表（無 server-side secret）
  - §A.6 部署後驗證 checklist
  - §A.7 雙軌說明（Pages 為主）
  - §A.8 URL 對照（Pages + GitHub）
- 版本號升級 v2.2.1 → v3.0.2
- 標頭加入 fleet-upgrade 標記 + 部署目標明確為 GitHub Pages
- 新增 `index.html` 根入口（meta refresh → `./dashboard.html`）

### Changed（變更）
- 升級對齊 SPEC v3.0 契約（fleet 統一規格）
- 檔案路徑升級：`SPEC.md`（repo 根目錄）→ `PRD/SPEC.md`（fleet 統一路徑）
- GHA workflow 新增 Pages 自動部署（4 jobs: lint / test / build / deploy）

### Status
- 2 個 HTML 入口：✅ all served
- 內部連結：✅ 0 失效
- 部署：✅ Pages（主）
- GHA: ✅ ci.yml 建立（4 jobs, 靜態 Pages deploy）

---

## [v2.2.1] · 2026-07-11 · 規格建立 by Sophia CPO

### Added
- §1 產品概述（問題陳述 / 目標使用者 / 核心價值 / Non-Goals）
- §3 MVP 範圍（5 個 FR + 8 個 AC）
- §4 技術架構（astrology.js + D3.js + GPT-4o-mini BYOK）
- §5 降級機制（API 失敗 → 本地 cache）
- §7 REST API 規格（OpenAI 代理 + 行星位置 cache）
- §10 附錄（競品分析 6 家）
- §11 市場驗證計畫
- §15 完整版（競品 6 家對照 + 預期收益 + 商業化評分 76/100）

### Status
- 純靜態 HTML 1 個入口（dashboard.html，~14.4 KB）
- 部署目標：TBD（Sprint 1 評估）
- 商業化評分：76/100（中等偏高，多源 + AI + 占星工具三引擎驅動）

### Notes
- 預期 M6 收益：NT$1.08M ARR（保守估計）
- 預期 M12 收益：NT$9.6M ARR（中等估計）
- LTV/CAC = 42（健康 SaaS）

---

## [v1.0] · 2026-05 · init

- 星座分析網站初始概念
- 多源 + AI 個人化解讀 + 12 星座 + 行星位置
- Freemium 商業模式
