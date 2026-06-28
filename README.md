# playmcp-reg-skill

Reusable Codex skill for registering MCP servers in PlayMCP and preparing Kakao Agentic Player contest submissions.

## What This Skill Does

- Verifies a deployed MCP endpoint before touching the PlayMCP form.
- Fills the PlayMCP developer-console registration flow repeatably.
- Handles required representative-image upload checks.
- Records evidence for `임시 등록`, `심사 요청`, and later approval follow-up.
- Keeps `Player 예선 참여` out of scope unless the user explicitly asks for final contest submission.

## Install

For a local Codex skill install, link or copy this repository into the Codex skills directory:

```bash
ln -s "$(pwd)" ~/.codex/skills/playmcp-reg-skill
```

For installers that fetch GitHub skill repositories, use this repository path with skill name `playmcp-reg-skill`. If the installer supports a `--path` option, use `--path .` because `SKILL.md` is at the repository root.

## Included Files

- `SKILL.md`: agent-facing operating procedure.
- `references/playmcp-registration-procedure.md`: detailed browser and verification workflow.
- `references/agentic-player-10-case-study.md`: 2026-06-28 evidence from the two MCPs already registered for review.
- `templates/mcp-registration-record.md`: copyable record for each new MCP.
- `evals/evals.json`: lightweight checks for future skill regression testing.

## Current Contest Boundary

As of 2026-06-28, these MCPs were temporarily registered and moved to review:

- `디자인 개선 미리보기` / `designPreview`
- `손그림 개념 튜터` / `sketchTutor`

`Player 예선 참여` was intentionally not submitted. Approval, public visibility, PlayMCP AI-chat testing, and final contest submission remain later steps.

