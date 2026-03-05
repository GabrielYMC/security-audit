# 🔒 security-audit

**面向 vibe coding 開發者的部署前安全稽核 Agent Skill。**

一個結構化的、以證據為基礎的安全檢查技能包，設計給 AI agent（Claude Code、Claude.ai 等）使用。讓 agent 在你把專案推上線之前，系統性地檢查 55 條安全規則，產出附有攻擊路徑證據的稽核報告。

## 為什麼需要這個？

Vibe coding 正在改變軟體開發的方式——你用自然語言描述需求，AI 幫你寫程式碼。但 AI 產生的程式碼經常包含開發者沒有手動審查過的安全漏洞：寫死的 API Key、缺少身份驗證的 API route、前端暴露的伺服器端密鑰、沒有參數化的資料庫查詢。

這個 skill 讓 AI agent 成為你的安全檢查官——在部署前系統性地掃過整個專案，用攻擊者的視角找出可被利用的漏洞，而不只是列出「可能有問題的地方」。

## 特色

**以證據為基礎的發現** — 每個 finding 都要求提供攻擊者前提條件（誰可以攻擊？需要什麼前置條件？）和完整的 source→sink 攻擊路徑。沒有證據的發現會被降級或移除，減少 false positive 噪音。

**彈性的稽核範圍** — 支援四種粒度：完整 repo、單一模組/目錄、單一檔案、或貼上的程式碼片段。小範圍稽核會明確列出假設條件。

**模組化架構** — SKILL.md 只有 79 行，是精簡的入口。詳細的方法論、bash 指令、報告模板分別放在 references/ 目錄中，agent 按需載入，不浪費 context window。

**不依賴外部工具** — 所有自動掃描都有 grep/bash 的 fallback 指令，在任何 Linux 環境都能跑。如果有 gitleaks、semgrep、npm audit 等工具可用，會自動升級到更精確的掃描。

**雙語支援** — 規則有中英文標題，報告會跟隨使用者的語言。

## 涵蓋範圍

8 個分類、55 條規則：

| 分類 | 規則數 | 涵蓋內容 |
|------|--------|---------|
| 01 — 機密與設定 | 11 | Hardcoded secrets、.env 洩漏、git 歷史殘留、CORS、依賴漏洞、debug mode |
| 02 — 存取控制與 API | 13 | 認證、授權、IDOR、JWT、OAuth、CSRF、WebSocket、rate limiting |
| 03 — 使用者輸入 | 7 | SQL injection、XSS、檔案上傳、SSRF、path traversal、ReDoS |
| 04 — 資料保護與隱私 | 6 | 密碼 hashing、加密、HTTPS、備份、個資法、log 洩漏 |
| 05 — 基礎設施與部署 | 6 | 資料庫暴露、SSH、防火牆、Docker、rollback、DNS |
| 06 — 監控與事件應變 | 4 | 錯誤追蹤、audit log、事件應變、uptime 監控 |
| 07 — AI/LLM 整合 | 4 | Prompt injection、AI 輸出 sanitize、花費限制、隱私揭露 |
| 08 — HTTP 標頭與 Cookie | 4 | Security headers、HSTS、cookie 安全屬性、session 管理 |

## 安裝

### Claude Code

```bash
# 從 GitHub 安裝
/plugin install YOUR_GITHUB_USERNAME/security-audit
```

### 手動安裝

```bash
# Clone 到你的 skills 目錄
git clone https://github.com/YOUR_GITHUB_USERNAME/security-audit.git
cp -r security-audit ~/.claude/skills/
```

### Claude.ai

上傳 `security-audit.skill` 檔案作為自訂 skill。

## 使用方式

安裝後，對你的專案說：

```
幫我做部署前的安全檢查
```

```
Check this project for security vulnerabilities before I deploy
```

```
我用 AI 寫的這個 app，上線前幫我看看有沒有安全問題
```

Agent 會自動讀取 SKILL.md，按照四個階段執行稽核，產出一份 `security-audit-report.md`。

## 檔案結構

```
security-audit/
├── SKILL.md                          ← 入口（79 行）：工作流程摘要 + 核心原則
└── references/
    ├── checklist.yaml                ← 規則庫（55 條規則，8 分類）
    ├── methodology.md               ← 方法論：完整的 bash 掃描指令 + 工具 fallback
    └── evidence-guide.md            ← 證據指南：finding 模板 + 報告模板
```

**為什麼這樣設計：** Agent 的 context window 是有限的。如果把所有內容塞在一個檔案裡，會佔掉太多 token。模組化架構讓 agent 只載入當下需要的文件——掃描 full repo 時讀 methodology.md，寫報告時讀 evidence-guide.md，規則庫按需查閱。

---

## 設計思維沿革

這個 skill 不是一次寫出來的。它經歷了幾個階段的演化，每個階段都解決了上一個版本的問題。記錄這個過程，是因為我相信思維的演化本身就有價值。

### 第一階段：從一份人類 Checklist 開始

最初的起點是一份給 vibe coding 新手工程師的部署前安全檢查清單——一個三大類、大約 20 項的列表，涵蓋機密管理、存取控制、使用者輸入驗證。它是寫給人看的，格式是普通的條列文字。

問題是：這份清單不完整。經過分析，我補上了 4 個缺少的分類（資料保護、基礎設施、監控、AI/LLM 整合），最終擴展到 7 個分類、46 條規則。

### 第二階段：為 AI Agent 設計格式

關鍵的轉折點是這個問題：**如果最終目的是讓 AI agent 來當安全檢查官，那這份清單應該是什麼格式？**

人類維護者需要：讀得懂、改得動、不需要寫程式就能新增規則。

AI agent 需要：明確的判斷標準（不是「注意安全」，而是「搜尋符合 `AKIA[0-9A-Z]{16}` 的字串」）、結構化欄位（severity、check_method）、能區分自動掃描和人工判斷的項目。

答案是 **YAML**——對人類友善（不用管括號和逗號），對程式完全可解析。每條規則都有 `detection_hint`（給 agent 的具體指令）、`check_method`（auto / semi / manual）、`severity`、`remediation`。

### 第三階段：從知識庫到可執行的 Skill

YAML 檔案只是「被動的知識」——agent 讀了它知道該查什麼，但不知道按什麼順序做、遇到問題怎麼處理、最後產出什麼。

這裡引入了 skill 的三層架構概念：
- **SKILL.md**（指揮官）——定義工作流程
- **checklist.yaml**（知識庫）——定義規則
- **scripts/**（工具箱）——執行自動化掃描

第一版包含了一個 `scan.py` Python 腳本和一個 `generate_report.py` 報告產生器。

### 第四階段：scan.py 的尷尬與方案抉擇

問題浮現了：scan.py 把掃描邏輯寫死在 Python 裡，跟 checklist.yaml 是分離的。新增一條 YAML 規則，scan.py 不會自動知道——你得維護兩個地方。

三個方案：
- **A：保留 scan.py 作為確定性預處理器** — 快但要雙重維護
- **B：移除 scan.py，讓 agent 直接跑 bash** — YAML 是唯一事實來源
- **C：讓 scan.py 動態讀取 YAML** — 最優雅但最複雜

選擇了**方案 B**，因為目標是在 Claude Code 環境中使用，agent 本來就有 bash 能力。scan.py 反而是多餘的中間層。

### 第五階段：從同類 Skill 學習

在重構之前，研究了 SkillsMP 上最相關的三個 skill：

**Trail of Bits (audit-context-building + differential-review)**——專業安全公司的做法。他們不做「一個 skill 包山包海」，而是拆成多個專精 skill。核心哲學：「Skills encode expertise rather than procedures.」他們的 SKILL.md 控制在 2000 字以內，詳細內容用 modular references。

**aleister1102 (security-audit)**——強調「evidence over volume」，每個 finding 要有 attacker prerequisites 和 source→sink chain。有「no fixes by default」原則——只報告問題，不自動修。支援多種 scope 粒度。

**matteocervelli (security-scanner)**——工具導向，列出 gitleaks、semgrep、bandit 等工具的指令和 fallback。提醒我們補上了 security headers 和 cookie 安全設定的檢查。

### 第六階段：重構

整合所有學到的東西：

1. SKILL.md 從 219 行砍到 79 行，細節移入 references/
2. 新增 evidence-guide.md，定義 finding 的證據標準和模板
3. methodology.md 整合所有 bash 指令，每個區塊有工具升級路徑
4. checklist.yaml 新增第 8 分類（HTTP 標頭與 Cookie），規則從 46 條增加到 55 條
5. 移除 scan.py 和 generate_report.py

每次重構都是在回答同一個問題：**怎麼讓 agent 更像一個有經驗的安全稽核員，而不是一個跑清單的機器人？** 答案是給它攻擊者的思維框架，而不只是更多的規則。

---

## 貢獻

歡迎提交 Issue 或 Pull Request。特別歡迎：

- 新增規則（請遵循 checklist.yaml 中的格式）
- 特定框架的 detection_hint 改進
- 誤報（false positive）回報
- 更多語言的支援

## 授權

MIT License

## 致謝

設計過程中參考了以下專案的架構和方法論：
- [Trail of Bits Skills](https://github.com/trailofbits/skills) — modular architecture 和 progressive disclosure 的典範
- [Anthropic Skills](https://github.com/anthropics/skills) — 官方 skill 格式規範
- [aleister1102/skills (security-audit)](https://lobehub.com/skills/aleister1102-skills-security-audit) — evidence-based finding 和 scope intake 的設計
