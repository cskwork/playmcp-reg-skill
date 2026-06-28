---
name: playmcp-reg-skill
description: Use when the user wants to register, test, temporarily save, request review for, or prepare an MCP server in PlayMCP or Kakao Agentic Player. Covers Vercel/remote MCP endpoint checks, required representative images, PlayMCP console form filling, evidence capture, and the boundary between 임시 등록, 심사 요청, 전체 공개, and Player 예선 참여.
---

# PlayMCP Registration Skill

## Decision Frame

Start by restating four facts:

1. Which MCP server is being registered.
2. Which deployed endpoint PlayMCP will call.
3. Which PlayMCP side effect is authorized: metadata check, `임시 등록`, `심사 요청`, `전체 공개`, or `Player 예선 참여`.
4. What must remain unclicked without fresh user approval.

Default boundary: do not click `Player 예선 참여` unless the user explicitly asks for final contest submission in the current task and the MCP is already approved and public.

## Required Inputs

Collect or infer these before opening the form:

- Repository URL and local checkout path.
- Public HTTPS MCP endpoint.
- Authentication mode.
- Korean display name.
- Stable identifier.
- One-sentence user benefit.
- Description for PlayMCP.
- Three conversation examples.
- Required representative image file.

If the representative image is missing, create or ask for one before `임시 등록`; PlayMCP treats it as required for home and detail surfaces.

## Verification Gate

Before form submission:

1. Inspect the repo for its existing check scripts.
2. Run the smallest relevant local checks, usually typecheck and tests.
3. Verify the live endpoint with a real MCP client:
   - connect to the endpoint;
   - list tools;
   - call one safe tool with harmless input.
4. In PlayMCP, click `정보 불러오기` and confirm tool names, descriptions, and parameter schemas render.

For SDK syntax or transport details, use current official docs or the repo's existing verification scripts. Do not guess transport code from memory.

## Browser Workflow

Use the current logged-in browser when available. Use Computer Use for native file-picker uploads or UI that browser automation cannot operate reliably.

Follow the detailed checklist in `references/playmcp-registration-procedure.md`:

1. Open `https://playmcp.kakao.com/console`.
2. Start `새로운 MCP 서버 등록`.
3. Fill endpoint, auth, name, identifier, description, examples, and image.
4. Click `정보 불러오기`; stop if metadata does not load.
5. Click `임시 등록` only after every required field is complete.
6. From the preview/detail page, add to `도구함` and run a PlayMCP `AI 채팅` usage test when possible.
7. Click `심사 요청` only after the authorized verification gate passes.
8. Record the status, visible tool count, and any screenshot or console evidence.

## Evidence Record

For every MCP, update or create:

- `docs/playmcp-registration-runbook.md` in the user's project.
- `docs/changelog/changelog-YYYY-MM-DD.md` with the decision, rejected alternatives, verification, and remaining boundary.
- One copy of `templates/mcp-registration-record.md` or an equivalent table.

Write `not verified` instead of implying success when a check was skipped or blocked.

## Contest Strategy

Prefer MCPs that are:

- Creative: visible or differentiated output, not a generic wrapper.
- Convenient: natural-language prompt to useful result.
- Stable: anonymous review path, deterministic enough for judges, clear errors.

For Kakao Agentic Player, treat review and final contest submission as separate states:

- `임시 등록`: draft saved in PlayMCP.
- `심사 요청`: Kakao review requested.
- `전체 공개`: only after approval.
- `Player 예선 참여`: final contest application; requires separate explicit approval.

## Reusable References

- Detailed flow: `references/playmcp-registration-procedure.md`
- 2026-06-28 completed review-request case: `references/agentic-player-10-case-study.md`
- Per-MCP record template: `templates/mcp-registration-record.md`

