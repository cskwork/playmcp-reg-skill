# Changelog 2026-06-28

## Create PlayMCP Registration Skill

Created a reusable Codex skill for PlayMCP and Kakao Agentic Player MCP registration.

Reasoning:

- Keep the skill at repository root so `playmcp-reg-skill` can be installed as a one-skill GitHub repository.
- Move long operational details into `references/` so `SKILL.md` stays fast for agents to read.
- Preserve the 2026-06-28 registration evidence as a case study, not as live truth for future runs.
- Treat `Player 예선 참여` as a separate final contest state because the user explicitly wants to do it later.

Alternatives rejected:

- Auto-submitting the contest form from this skill: rejected because review approval, public visibility, and final user confirmation are separate gates.
- Embedding only the two existing MCPs: rejected because the user wants a repeatable process for adding more MCPs.
- Putting all detail in `SKILL.md`: rejected because long skills are slower and easier for agents to misuse.

Verification:

- Skill package files were created under `playmcp-reg-skill/`.
- The current case study includes both MCPs moved to `심사 중` and marks PlayMCP AI-chat testing plus final contest submission as pending.

