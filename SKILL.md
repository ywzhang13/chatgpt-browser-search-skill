---
name: chatgpt-browser-search
description: Use ChatGPT in a real browser session to perform web research and return structured findings. Trigger when the user explicitly asks to "用 ChatGPT 搜索/查資料/再試一次用 ChatGPT 查" or wants results produced by ChatGPT itself (not direct web_search/web_fetch).
---

# ChatGPT Browser Search

Use this workflow when the user wants the search done *inside ChatGPT*.

## Quick workflow

1. Open ChatGPT in the host user browser.
2. Ensure the chat input is visible (take a fresh snapshot before typing).
3. Send a focused prompt with output format requirements.
4. Wait for generation to finish.
5. Read the on-screen response and summarize for the user.

## Browser profile rules

- Prefer `profile="user"` for signed-in browsing.
- If `profile="user"` is unavailable or closed-page errors appear, reopen ChatGPT and continue.
- Keep using the same `targetId` once a tab is opened.

## Prompt template (copy/adapt)

Use this exact structure to improve output quality:

```text
請搜尋並整理「<主題>」的最新資訊。
要求：
1) 先給 5-10 條重點
2) 分成：新增功能 / 修復 / 部署與設定變更
3) 若版本命名有差異（例如 tag 與 npm 版本不同）請註明
4) 用繁體中文、精簡條列
```

## Wait-and-read rules

- After submit, wait in chunks (5-15s) and snapshot again.
- If still streaming, continue one more wait cycle; avoid tight loops.
- If response is long, summarize the visible key points instead of dumping raw text.

## Failure handling

- If browser tool is temporarily unavailable/timeouts, tell the user immediately and switch to fallback (`web_fetch` official release page) only if user accepts.
- If ChatGPT is not logged in or asks for interaction, ask the user to complete login and then continue.
- If element refs become stale, take a fresh snapshot and retry with new refs.

## Response format to user

Always return:

1. One-line status (done / partial / blocked)
2. Key findings (bullets)
3. Optional next action (e.g., "要不要我整理成升級 checklist")

## Maintenance policy (important)

For browser-based ChatGPT research tasks:

- Read and follow this skill first.
- If a new failure mode appears, add it to **Failure handling**.
- If a better prompt pattern is discovered, update **Prompt template**.
- If OpenClaw browser API behavior changes, update **Browser profile rules** and wait strategy.
- Keep instructions concise; prefer practical rules over long explanations.
