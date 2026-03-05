# Evidence Guide: Writing Security Findings

Every finding must be credible — meaning an attacker can actually exploit it.
This guide defines how to structure findings and the overall report.

---

## The Evidence Standard

A finding without evidence is just noise. Before reporting anything, ask yourself:

1. **Who is the attacker?** An anonymous internet user? An authenticated user?
   An admin? Someone with network access?
2. **What do they need?** What prerequisites must be true for this to be exploitable?
3. **How do they exploit it?** What's the step-by-step path from attacker action to impact?
4. **What's the impact?** Data breach? Account takeover? Financial loss? Denial of service?

If you can't answer these questions, it's not a finding — it's a concern. Downgrade
it to a note or drop it entirely.

---

## Finding Template

Use this format for every finding in the report:

```
### [STATUS] RULE-ID — Title (Severity)

**位置：** `path/to/file.ts:42`

**攻擊者前提：**
- 需要：[what the attacker needs — e.g., unauthenticated internet access / valid user account / physical access]
- 知道：[what the attacker needs to know — e.g., target user's ID / API endpoint URL]

**攻擊路徑：**
source: [where attacker-controlled input enters]
  → [processing step 1]
  → [processing step 2]
  → sink: [where the damage happens]

**影響：** [concrete impact — e.g., read any user's personal data, execute arbitrary SQL, steal session tokens]

**證據：**
```code
// the actual vulnerable code, with the dangerous part highlighted
const user = await db.query(`SELECT * FROM users WHERE id = ${req.params.id}`);
//                                                         ^^^^^^^^^^^^^^^^
//                                                         unsanitized user input
```

**修復建議：** [suggested fix approach — brief, not a full code review]
```

---

## Status Values

| Status | Meaning | Use when |
|--------|---------|----------|
| `FAIL` | Confirmed vulnerability | You can demonstrate the exploitation path |
| `WARNING` | Likely vulnerable but needs verification | Pattern matches but context is ambiguous |
| `PASS` | Checked and secure | The control is properly implemented |
| `N/A` | Rule doesn't apply | Tech stack or architecture makes this irrelevant |

---

## Examples of Good vs Bad Findings

### ❌ Bad Finding (no evidence)

```
### [FAIL] INP-001 — SQL Injection (Critical)
The application may be vulnerable to SQL injection.
```

Why it's bad: No file, no line, no code, no attacker path. This is useless.

### ✅ Good Finding (with evidence)

```
### [FAIL] INP-001 — SQL Injection (Critical)

**位置：** `src/api/users.ts:28`

**攻擊者前提：**
- 需要：任何已登入的使用者帳號
- 知道：API endpoint URL（/api/users/search）

**攻擊路徑：**
source: req.query.name (使用者搜尋輸入)
  → 直接拼接進 SQL 查詢字串（第 28 行）
  → 無任何 sanitization 或 parameterization
  → sink: db.query() 執行惡意 SQL

**影響：** 攻擊者可讀取、修改或刪除資料庫中的任意資料，
包括其他使用者的個人資訊和密碼 hash。

**證據：**
```typescript
// src/api/users.ts:28
const results = await db.query(
  `SELECT * FROM users WHERE name LIKE '%${req.query.name}%'`
  //                                     ^^^^^^^^^^^^^^^^
  //                                     直接拼接，未參數化
);
```

**修復建議：** 使用 parameterized query：
`db.query('SELECT * FROM users WHERE name LIKE $1', [`%${name}%`])`
```

### ❌ Bad Finding (false positive)

```
### [FAIL] SEC-001 — 程式碼中寫死的機密 (Critical)
Found API key in src/config.ts: NEXT_PUBLIC_STRIPE_KEY
```

Why it's bad: `NEXT_PUBLIC_` prefix means this is intentionally exposed to the client.
Stripe publishable keys are designed to be public. This should be `PASS` with a note.

### ✅ Correct handling of the above

```
### [PASS] SEC-001 — 程式碼中寫死的機密
src/config.ts 中的 NEXT_PUBLIC_STRIPE_KEY 是 Stripe 的 publishable key，
設計上就是公開的，不構成安全風險。已確認沒有 secret key 暴露在前端。
```

---

## Report Structure

The full report should follow this template:

```markdown
# 🔒 安全稽核報告

**專案：** [project name]
**範圍：** [full repo / specific module / single file]
**技術棧：** [detected tech stack]
**稽核日期：** [date]

---

## 部署建議

### [🚫 BLOCK / ⚠️ REVIEW / ✅ PASS] — [one-line reason]

---

## 假設與限制
（for scopes smaller than full repo, or to note what wasn't checked）

- [assumption 1]
- [assumption 2]
- 本次稽核為程式碼審查，非滲透測試。無法驗證執行時行為、雲端 IAM 設定、或網路層配置。

---

## 摘要

| 嚴重程度 | 發現數 |
|---------|--------|
| 🔴 Critical | N |
| 🟠 High | N |
| 🟡 Medium | N |
| 🔵 Low | N |

---

## 發現（按嚴重程度排列）

### 🔴 Critical

[findings using the template above]

### 🟠 High

[findings]

### 🟡 Medium

[findings]

---

## ✅ 通過的項目

- **SEC-001** 程式碼中寫死的機密 — 未發現 hardcoded secrets
- **INP-001** SQL Injection — 所有查詢使用 parameterized query
- ...

---

## 📋 需要人工確認的項目

以下項目超出自動化掃描範圍，建議人工檢查：

- [ ] **DAT-004** — 資料庫備份策略
- [ ] **DAT-005** — 隱私權政策與個資法合規
- [ ] **MON-001** — 錯誤追蹤系統（Sentry 等）
- [ ] **MON-003** — 事件應變計畫
- [ ] **MON-004** — Uptime 監控
- ...

---

## 修復優先順序

### 立即修復（部署前必須完成）
1. [critical finding] — [what to do]

### 儘快修復（強烈建議在部署前完成）
1. [high finding] — [what to do]

### 快速修復（< 5 分鐘可完成）
1. [quick wins grouped together]

### 需要架構調整
1. [items that require significant refactoring]

---

*此報告由 security-audit skill 產生。涵蓋自動化掃描與程式碼審查結果。
標記為「需要人工確認」的項目需要開發者另行檢查。*
```

---

## Severity Calibration

To avoid over- or under-rating, use these anchors:

| Severity | Anchor Examples |
|----------|----------------|
| Critical | Hardcoded DB password, SQL injection with no auth required, admin panel without any auth |
| High | XSS in user-facing pages, IDOR on sensitive data, missing rate limit on login, CORS wildcard with credentials |
| Medium | Missing security headers, debug mode on, error messages exposing internals, no CSRF on non-critical forms |
| Low | Missing HSTS, no audit logging, suboptimal cookie settings on non-sensitive cookies |

When in doubt, ask: "Can an unsophisticated attacker cause real damage with this?"
If yes → Critical or High. If it requires a chain of unlikely conditions → Medium or Low.
