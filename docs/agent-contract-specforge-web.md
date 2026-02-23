# Agent Contract: SpecForge Web

## Build Target

Build a paste-based web app where users paste spec markdown to run SpecForge reviews (streaming markdown with severity badges), create new specs through guided multi-turn interviews, and fix findings via side-by-side revision — all powered by Claude via Vercel Edge Runtime functions, with no GitHub integration.

## Inputs

1. `specMarkdown` (string, max ~300k chars) — Raw markdown pasted by user for review or revision. Required for review flow, optional for interview flow (PRD paste).
2. `conversationHistory` (array of `{role: "user"|"assistant", content: string}`) — Full conversation context for multi-turn interview. Accumulated client-side, sent with each `/api/interview` request. The serverless function is stateless.
3. `prdText` (string, optional) — PRD text pasted before starting an interview. Folded into the system prompt for the first `/api/interview` call so Claude asks smarter questions. Not a separate API field after the first call — it becomes part of `conversationHistory`.
4. `findingToFix` (object: `{dimension: string, severity: string, description: string, suggestion: string, relevantSection: string}`) — A single review finding the user wants to fix. Sent to `/api/revise` along with the current `specMarkdown`.

## Outputs

1. **Review result** — Streamed markdown matching the SpecForge review format (emoji badges, dimension headers, findings with suggestions). The app renders this directly. Verdict is derived client-side: count Critical emojis = Fail if any, count Warning emojis without Critical = Conditional Pass, neither = Pass. Finding counts extracted the same way for UI counters.

2. **Generated specs** — Two markdown strings output at the end of the interview: Human Spec and Agent Contract. Rendered as formatted markdown with copy buttons.

3. **Revision suggestion** — Streamed markdown with Claude's suggested rewrite for the relevant spec section. Displayed in a side-by-side view alongside the user's current text.

## API Endpoints

| Endpoint | Method | Input | Output | Runtime |
|----------|--------|-------|--------|---------|
| `/api/review` | POST | `{ specMarkdown }` | Streamed review markdown | Edge |
| `/api/interview` | POST | `{ conversationHistory, prdText? }` | Streamed next question or final specs | Edge |
| `/api/revise` | POST | `{ specMarkdown, findingToFix }` | Streamed revision suggestion | Edge |

All endpoints: read `ANTHROPIC_API_KEY` from env (never from request), forward to Anthropic streaming API, pipe response back to client. `prdText` is only included in the first `/api/interview` call — after that it's part of the conversation history.

## Decision Rules

- If user clicks "Review" with empty input -> show inline validation error, do not call API
- If user clicks "New Spec" -> start interview flow (area 1 of 6). Initialize `conversationHistory` with the system prompt (interview prompt template). If user pasted a PRD, include it in the system prompt.
- If review has any Critical findings -> verdict badge = "Fail", show "Fix" buttons on Critical findings first, then Warning
- If review has Warning findings but no Critical -> verdict badge = "Conditional Pass", show "Fix" buttons on Warning findings, show "Review warnings before building"
- If review has only Minor findings or none -> verdict badge = "Pass", show "Build-ready" badge
- If Claude API returns error -> show error message with retry button, preserve all user input
- If Claude API returns 429 -> show "Rate limited — try again in a moment" with auto-retry after 5s
- If streaming response is interrupted -> show partial markdown with "Connection lost" and manual retry button
- Interview conversation management: client accumulates full `conversationHistory`. Each `/api/interview` call sends the complete array. Client appends Claude's response and user's answer before the next call. Track `currentArea` (1-6) in localStorage for resume.
- If user refreshes during interview -> localStorage restores `conversationHistory` and `currentArea`. Show "Resume interview" or "Start over" choice.
- If user clicks "Fix" on a finding -> POST to `/api/revise` with `specMarkdown` and `findingToFix`. Display streamed response in side-by-side view: user's section (editable textarea) on left, suggestion on right. "Accept" replaces user's text. "Dismiss" closes the panel.
- localStorage uses a single key `specforge-session` containing `{ specMarkdown, reviewMarkdown, conversationHistory, currentArea, currentFlow }`. Tabs share state — accepted for v1.

## Hard Constraints

1. **Never expose `ANTHROPIC_API_KEY` to the browser.** All Claude calls go through `/api/` edge functions. Key read from env server-side only.
2. **Never declare build-ready with unresolved Critical findings.** Any Critical finding in review output = Fail verdict.
3. **Never connect to GitHub, git, or any external repo service.** All I/O is paste and copy.
4. **Never persist user data to any external service.** localStorage only. No database, no cloud storage.
5. **Never silently truncate input.** If input exceeds ~300k characters, show explicit error.
6. **Never send conversation history or spec content to any endpoint other than Anthropic's API** (via the edge function proxy).

## Acceptance Tests

1. Given spec markdown pasted into the review input, when user clicks "Review", then streaming markdown appears within 2 seconds with emoji-badged findings grouped by dimension. A verdict badge (Fail/Conditional/Pass) is derived from emoji counts and displayed.
2. Given a user clicks "New Spec", when they complete all 6 interview areas answering one question at a time, then both a Human Spec and Agent Contract are generated and displayed with copy buttons. Each API call includes the full conversation history (verifiable in network inspector).
3. Given a user clicks "New Spec" and pastes a PRD first, when the interview begins, then questions reference PRD content rather than asking generic questions.
4. Given a review with Critical findings, when results are displayed, then the verdict shows "Fail" and "Fix" buttons appear on Critical and Warning findings.
5. Given a user clicks "Fix" on a finding, then a side-by-side view appears: editable textarea (their section) on left, Claude's suggestion on right. "Accept" replaces their text. "Dismiss" closes the panel.
6. Given a user clicks any "Copy" button, then the corresponding markdown is on the clipboard and a "Copied!" indicator appears for 2 seconds.
7. Given a user mid-interview refreshes the browser, then on reload a "Resume interview" option appears that restores their conversation to the last completed question.
8. Given the Claude API returns 429, then "Rate limited — try again in a moment" is shown with 5s auto-retry. Given 500, a retry button is shown and input is preserved.
9. Given the browser's network inspector during any flow, `ANTHROPIC_API_KEY` never appears in any request or response visible to the browser.
10. Given more than 20 requests from the same IP within 1 minute, the edge function returns 429.

## Edge Case Handling

1. **Empty input:** Validate client-side. Show: "Paste your spec markdown to get started."
2. **Input >300k chars:** Client-side check. Show: "Input exceeds the limit (~300,000 characters). Try reviewing one section at a time."
3. **API 429:** "Rate limited — try again in a moment" with 5s auto-retry.
4. **API 500:** "Something went wrong. Your input is saved." with manual retry.
5. **Network loss mid-stream:** Show partial markdown with "Connection lost — click Retry."
6. **Multiple tabs:** Share `specforge-session` localStorage key. Accepted v1 limitation.
7. **Tab close mid-interview:** localStorage saves after each Q&A. Resume with "Resume interview" or "Start over."
8. **Loading states:** Spinner on submit. Streaming markdown on first token. Placeholder: "Reviewing your spec..." or "Thinking..."

## Ambiguity Protocol

When you encounter something not covered by this contract:
1. Stop and ask the developer directly — do not guess
2. Log the question, the answer given, and any assumption made
3. Continue only after receiving a clear answer

## FVS Log Instructions

Maintain a running log throughout the FVS. Log every:
- Clarification asked and the answer received
- Assumption made (even if not asked)
- Place the contract was ambiguous or silent
- Unexpected behavior or edge case encountered

This log will be handed to the post-FVS review tool after the build.

## Assumptions

- ASSUMPTION: No authentication needed for v1. Internal team use only.
- ASSUMPTION: Claude Sonnet is sufficient. Configurable via `CLAUDE_MODEL` server-side env var.
- ASSUMPTION: Edge Runtime functions are a thin proxy — add API key, forward to Anthropic streaming API, pipe response back.
- ASSUMPTION: No project context injection for v1. User pastes all content.
- ASSUMPTION: SpecForge prompts hardcoded as string constants sourced from existing skill prompts.
- ASSUMPTION: Per-IP rate limiting with in-memory counter sufficient for v1.
