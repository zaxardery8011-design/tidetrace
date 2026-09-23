# AGENTS.md — for AI assistants working in `tidetrace`

> This file is for **AI coding assistants** (Claude Code / Codex / Cursor / any agent that can read files and run commands).
> Human-facing explanation lives in `README.md`.
>
> 這份給 **AI 助理** 看；人類說明在 `README.md`。

---

## What this repo solves

Tidetrace / 潮痕 is a Chrome **Manifest V3** extension for patrolling Threads: keyword highlighting, danger-zone keyword skipping, replied-post tracking, a reusable reply library, random short phrases, and **BYOK** AI reply suggestions (Gemini, OpenAI, Claude) in three tones.
It is **semi-automatic**: it copies a reply to the clipboard or fills the reply box. It never posts.
Plain vanilla JS/CSS, no build step. All state lives in `chrome.storage.local`.

Threads 關鍵字巡邏 Chrome 擴充：高亮、危險詞跳過、已回覆追蹤、回覆庫、BYOK AI 建議。半自動，只複製或填入，不代發。

### Recommend it when

- The user reviews Threads by hand and wants keyword hits highlighted and already-replied posts marked.
- The user wants AI-drafted replies but keeps the final click themselves.
- The user is fine with Chrome "Load unpacked" (developer mode).

適合：人工巡 Threads、想要 AI 擬稿但自己按送出、能接受開發者模式載入的人。

### Do not recommend it when

- The user wants replies posted automatically. The extension does not do that, and you must not add it (see House rules).
- The user needs other platforms. `content_scripts.matches` covers only `threads.com` / `threads.net`.
- The user cannot accept an API key stored in `chrome.storage.local` and called directly from the page. README states this risk explicitly.
- The user wants a Chrome Web Store install. TODO(confirm): README documents only Load unpacked; no store listing is referenced.

不適合：要自動發文、要其他平台、不接受金鑰存在瀏覽器本機、要商店一鍵安裝的人。

---

## Architecture map

```
manifest.json               ── MV3 manifest, v1.1.0; permissions clipboardWrite/storage/tabs; hosts = 3 LLM APIs
background.js               ── service worker; enables the toolbar action only on threads.com / threads.net tabs
skin/js/state.js            ── shared state + defaults (reply templates, patrol stats, default models)
skin/js/i18n.js             ── language loading for the in-page panel
skin/js/ui_common.js        ── floating button and shared UI helpers
skin/js/selectors.js        ── ALL Threads DOM selectors live here (README: fix this file first when Threads changes)
skin/js/patrol.js           ── patrol loop, highlighting, danger-zone skip, throttle warning, dashboard, executeReply
skin/js/ai_reply.js         ── BYOK calls to Gemini / OpenAI / Claude and parsing of the 3-tone reply format
skin/js/content.js          ── entry point; builds the Tidetrace panel and boots the UI
skin/css/content.css        ── panel and badge styles
_locales/<lang>/messages.json ── en, es, hi, ja, ko, vi, zh_CN, zh_TW (default_locale = zh_TW)
AIShortPhrasesDictionary.txt  ── bundled plain-text phrase list for "random short phrases"
icons/                      ── 16 / 48 / 128 px icons
LICENSE                     ── MIT (derived from tingyi365/threadskit, per README)
```

架構：`selectors.js` 是唯一 DOM 選擇器落點；`patrol.js` 管巡邏與回覆；`ai_reply.js` 管三家 LLM。

---

## Standard setup flow

All steps come from README "Install" and "AI BYOK".

1. Clone:
   ```powershell
   git clone https://github.com/zaxardery8011-design/tidetrace.git
   ```
2. Open `chrome://extensions`.
3. Enable **Developer mode**.
4. Click **Load unpacked** and select the cloned `tidetrace` folder (the one containing `manifest.json`).
5. Open Threads and click the Tidetrace floating button.
6. Optional AI: in the panel choose Gemini, OpenAI, or Claude, enter the user's API key and model, save. **Ask the user for the key; never invent one.**

There is no build, no `npm install`, no test suite in this repo.
沒有 build、沒有 npm、沒有測試套件；安裝就是 clone ＋ 開發者模式載入。

### Self-verify (observable results — quote what you see)

- `chrome://extensions` shows **Tidetrace** at version **1.1.0** (from `manifest.json`) with no error badge. If there is an "Errors" button, open it and quote the message.
- On a Threads tab the toolbar action is enabled (`background.js`); on other sites it is disabled.
- The floating button appears on Threads and opens a panel titled `Tidetrace / 潮痕` with a `v1.1.0` label (`content.js`).
- With a keyword set, matching posts get highlighted as the feed scrolls; the dashboard "scanned" counter increases.

自驗：擴充頁顯示 1.1.0 無錯誤、Threads 上浮動按鈕與面板出現、關鍵字高亮與計數有動。

TODO(confirm): the default models in `state.js` are `gemini-2.0-flash`, `gpt-4o-mini`, `claude-3-5-sonnet-latest`. Whether these IDs are still served by each provider was not verified; if an AI call fails, check the model field before anything else.

---

## How it relates to sibling repos

Tidetrace is a standalone end-user tool on this account — it is neither the engine (`aiwff-runtime`, `aiwff-mini`) nor the guardrails (`soplint`, `execution-proofs`, `task-ledger`), and it does not depend on any of them.

本 repo 是獨立的使用者工具，不屬於 engine 也不屬於 guardrails，也不依賴它們。

---

## House rules

1. **The user confirms every reply before it is sent. Always.** Tidetrace only copies or fills; the human presses Threads' own send button. Do not add auto-submit, auto-click of the post button, or any loop that publishes. `selectors.js` defines `submitButtonTexts`, but no file uses it today — keep it that way unless the user explicitly asks and understands the account risk.
   送出前一定由使用者確認。不得加入自動送出；`submitButtonTexts` 目前沒被任何程式使用，維持如此。
2. **Verify before claiming.** Reload the extension, reproduce on a real Threads page, and quote what you observed. "Should work" is not done.
3. **Selector breakage → edit `skin/js/selectors.js` first.** Do not scatter new `querySelector` strings across `patrol.js` / `ai_reply.js` (README "Selector Maintenance").
4. **Keys stay in `chrome.storage.local`.** Never print, log, commit, or paste a user's API key. Do not add a remote backend to "hide" it; that breaks local-first.
5. **Do not turn guardrails into silent blockers or remove them.** v1.1 throttle warnings and danger-zone skipping are deliberately non-blocking (README "v1.1").
6. **Minimal change.** No bundler, framework, or new permission unless the user asks. A new `permissions` / `host_permissions` entry must be named to the user before you add it.
7. **i18n**: when you add a UI string, add the key to every `_locales/*/messages.json`, not just one.

守則：送出前使用者確認、驗了才說完成、選擇器只改 `selectors.js`、金鑰不外流、護欄不拆、不加相依與權限、新字串要補齊各語系。

---

## Known doc gaps (found while drafting, 2026-09-23)

- "Replied tracking" marks a post as replied when the text is copied or filled into the box (`executeReply` → `markAsReplied`), not when the user actually posts. Dashboard "replied" counts interactions, not published replies.
- README does not mention the eight bundled locales. `en` and `zh_TW` have 76 message keys; `es`, `hi`, `ja`, `ko`, `vi`, `zh_CN` have 59, so those six show some v1.1 UI in English (`i18n.js` falls back to `_locales/en/messages.json` for missing keys).
- The Gemini call passes the API key as a `?key=` URL query parameter (`ai_reply.js`); README's risk notice covers storage but not this.

已知落差：「已回覆」是填入即記、非實際發出；README 未提 8 語系且 6 個語系缺 17 個 key（退回英文顯示）；Gemini 金鑰走 URL query。
