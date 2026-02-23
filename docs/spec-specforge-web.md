# Spec: SpecForge Web

## Overview

SpecForge Web is a paste-based web UI that brings spec-driven development to the browser. Team members paste spec markdown or PRDs, run SpecForge reviews with severity-rated feedback, create new specs through guided interviews, and copy polished output back to their repos. No GitHub integration — all input/output happens via paste and copy.

## Trigger / Input

- User navigates to the SpecForge Web app (hosted on Vercel)
- **Review flow:** User pastes existing spec markdown into a text area and clicks "Review"
- **Interview flow:** User clicks "New Spec", optionally pastes a PRD, and walks through a guided 6-area interview
- **Revision flow:** After a review surfaces Critical or Warning findings, user clicks "Fix" on a finding to get a side-by-side editor with Claude's suggested rewrite
- Input is plain text (markdown). No file uploads, no GitHub connections, no repo access.

## Expected Output

1. **Review output:** Claude outputs the review as streaming markdown matching the SpecForge review prompt format — emoji severity badges, dimension headers, and findings. The app renders this markdown directly. To extract the verdict and finding counts for UI elements (verdict badge, counters), the app parses the rendered output with simple pattern matching: count emoji occurrences, derive verdict from Critical count (any Critical = Fail, only Warning = Conditional Pass, neither = Pass).

2. **Interview output:** Two generated documents from the same interview:
   - Human Spec (readable by PM/developer)
   - Agent Contract (structured for autonomous dev handoff)
   Both rendered as formatted markdown with a "Copy" button.

3. **Revision output:** Side-by-side view — user's current spec section on the left (editable textarea), Claude's suggested rewrite on the right. User can accept (replaces their text), edit manually, or dismiss. After fixing findings, user clicks "Re-review" to run a fresh review pass.

**Example — Review flow:**

Input (pasted):
```markdown
## Spec: Login Feature
**Overview**
Users can log in.
**Success Criteria**
1. Login works correctly.
```

Output (streamed markdown):
```
## Spec Review

**Overall Assessment**
This spec is not ready to build from. It lacks most required sections and the single success criterion is untestable.

**Issues Found**

Critical — "Login works correctly" is not testable. Define what "correctly" means: valid credentials -> session token returned, invalid credentials -> error message with code, locked account -> specific behavior.

Critical — Missing required sections: Trigger/Input, Constraints, Never Do, Edge Cases. A developer cannot build from this.

Important — "Users can log in" is ambiguous. Log in how? Username/password? SSO? Magic link? Specify the auth method(s).
```

Rendered in the app with a **Fail** verdict badge and "Fix" buttons on each finding.

## Constraints

- **Stack:** Vite + React + TypeScript + Tailwind CSS v4 + shadcn/ui
- **Backend:** Vercel serverless functions (Edge Runtime for streaming endpoints) handle Claude API calls. `ANTHROPIC_API_KEY` provided as a Vercel environment variable. The API key is never exposed to the browser — all Claude calls go through `/api/` edge functions.
- **Vercel plan:** Pro plan recommended (60s function timeout). Streaming endpoints (`/api/review`, `/api/interview`, `/api/revise`) use Edge Runtime to avoid timeout issues with long responses.
- **Deployment:** Vercel (static SPA + serverless/edge functions)
- **Repo:** `teachingcom/specforge-web`
- **No GitHub integration.** No OAuth, no repo browsing, no PR creation, no file commits. Paste in, copy out.
- **No authentication for v1.** Internal team use. If needed later, add Vercel password protection or a simple shared secret.
- **No persistent storage for v1.** Specs live in the user's clipboard/repo, not in a database. localStorage holds the current session so a refresh doesn't lose work.
- **Claude model:** Sonnet (fast, cost-effective). Configurable via server-side `CLAUDE_MODEL` env var.
- **Streaming:** All Claude responses stream to the UI via Edge Runtime as markdown. The client renders tokens as they arrive.
- **Rate limiting:** Basic per-IP rate limiting on edge functions (e.g., 20 requests/minute) to prevent API key abuse. Implement via Vercel Edge Middleware or in-function logic with a simple in-memory counter.
- **SpecForge prompts:** The review prompt (5 dimensions, severity criteria) and interview prompt (6 areas, question flow) are hardcoded as string constants in the app's source code, sourced from the existing SpecForge skill prompts.

## Never Do

1. **Never expose the API key to the browser.** All Claude API calls go through Vercel edge functions. The `ANTHROPIC_API_KEY` must only exist server-side.
2. **Never declare a spec "build-ready" that has unresolved Critical findings.** A review with any Critical findings must show Fail verdict.
3. **Never silently drop user input.** If a paste exceeds ~300,000 characters, show a clear error with the limit — don't truncate silently.
4. **Never auto-save to any external service.** No GitHub, no database, no cloud storage. The user controls where their specs live.

## Success Criteria

1. **Review flow works end-to-end:** User pastes spec markdown -> clicks Review -> sees streaming markdown response -> sees severity-rated findings -> sees verdict badge derived from emoji counts (Fail/Conditional Pass/Pass).
2. **Interview flow works end-to-end:** User starts new spec -> optionally pastes PRD -> answers questions one at a time across 6 areas (conversation accumulates client-side) -> receives both Human Spec and Agent Contract as formatted, copyable markdown.
3. **Revision flow works end-to-end:** User clicks "Fix" on a Critical or Warning finding -> sees side-by-side view (their spec section editable on left, Claude's suggestion on right) -> accepts, edits, or dismisses -> clicks "Re-review" to validate fixes.
4. **Copy-to-clipboard works:** Each output section has a copy button that puts the markdown on the clipboard with a success indicator.
5. **Streaming responses:** First token appears within 2 seconds of submit. No blank screen while waiting.
6. **API key stays server-side:** The browser never sees or sends the Anthropic API key. Verifiable via network inspector.
7. **Session survives refresh:** localStorage preserves the current spec text, review results, and interview conversation so a browser refresh doesn't lose work.

## Edge Cases

- **Empty paste:** Show inline validation ("Paste your spec markdown to get started"), don't call API
- **Input too large (>300k chars):** Show error: "Input exceeds the limit (~300,000 characters). Try reviewing one section at a time."
- **API rate limit or error (429/500):** Show friendly error with retry button, preserve user input. For 429: "Rate limited — try again in a moment."
- **Network loss mid-stream:** Show partial markdown received so far with "Connection lost" indicator and retry button
- **Multiple browser tabs:** Tabs share localStorage state. Accepted limitation for v1.
- **User closes tab mid-interview:** localStorage saves conversation history after each Q&A exchange. On return, show "Resume interview" or "Start over" choice.
- **Serverless function timeout:** Edge Runtime streaming avoids this. If a non-streaming call times out, show "Request timed out — try with a shorter input."
- **Loading states:** Show spinner/skeleton on submit. Transition to streaming markdown on first token.
- **App title:** Browser tab shows "SpecForge" as the page title.

## Assumptions

- ASSUMPTION: No authentication needed for v1. Internal team use. Vercel password protection is the fallback.
- ASSUMPTION: Claude Sonnet is sufficient for reviews and interviews. Configurable via `CLAUDE_MODEL` server-side env var.
- ASSUMPTION: Edge Runtime functions are a thin proxy — add API key, forward to Anthropic streaming API, pipe response back.
- ASSUMPTION: No project context injection for v1. User pastes everything the review/interview needs.
- ASSUMPTION: SpecForge prompts are hardcoded string constants sourced from existing skill prompts.
- ASSUMPTION: Per-IP rate limiting with in-memory counter is sufficient for v1.
