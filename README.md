# OWASP 安全審核 OWASP Security Audit

按 OWASP Top 10 審核自己擁有或獲授權嘅程式碼安全，唯讀優先、逐項驗證發現。

## 用途
呢個係一個俾 AI 助手（例如 Muse）用嘅 Skill：將上面嘅工作流程寫成 `SKILL.md`，助手喺相關任務時按流程做，唔使每次重新交代規則。

## 適用場景
- 按 OWASP Top 10 審核自己擁有或獲授權嘅程式碼安全，唯讀優先、逐項驗證發現。
- 需要可重複、可核實、講清限制嘅交付，而唔係即興估算。

## 點裝
1. 將呢個倉庫嘅 `SKILL.md`（同 `skill.yaml`，如有）複製到你助手嘅 custom-skills 目錄下一個新資料夾，例如 `custom-skills/owasp_security_audit/`。
2. 重新載入／重啟助手，確認技能清單搵到呢個技能。
3. 唔需要額外 API Key；如流程涉及第三方服務，會先問你先用。

> 唔同助手平台嘅技能目錄位置可能唔同，請跟返你平台嘅文件；本倉庫唔提供官方安裝指令。

## 點用（例子）
- 「幫我按 OWASP Top 10 審核呢個倉庫，唯讀，逐項驗證先報告。」
- 「Audit my own web app code for OWASP Top 10 issues before release.」

## 限制同安全邊界
- 只審核用戶擁有或有書面授權嘅程式碼同資產；唔掃描、唔探測他人系統，唔做入侵測試、唔寫 exploit。
- 發現憑證只標位置同類型，唔複製內容；修補先經用戶批准。

## 授權
MIT，見 [LICENSE](LICENSE)。內容為原創撰寫；如有借鑑概念來源，已喺 `SKILL.md` 致謝並註明授權，唔複製原文。

---

## English

Read-only-first OWASP Top 10 security audit skill for code you own or are authorised to review, with verified findings only.

**Install:** copy `SKILL.md` (and `skill.yaml` if present) into a new folder under your assistant's custom-skills directory, then reload the assistant. No extra API key is required; third-party services are only used with your explicit choice.

**Use:** ask in your own language, for example: “Audit my own web app code for OWASP Top 10 issues before release.”

**Limits:** see the Chinese section above — findings only cover what was actually checked, unverified items are labelled, and private data is not uploaded to third parties.

**License:** MIT. Original writing; any concept sources are credited in `SKILL.md`.
