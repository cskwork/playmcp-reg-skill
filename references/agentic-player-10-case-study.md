# Agentic Player 10 Case Study

Date: 2026-06-28

This records the completed PlayMCP review-request work that motivated the reusable skill.

## Decision

Use two already deployed MCPs as the first contest pair:

1. `sketch-tutor-mcp`: education and learning content.
2. `live-design-patch-mcp`: visual design diagnosis and before/after preview.

Reason: both had public Vercel HTTPS endpoints, distinct user jobs, and successful PlayMCP metadata loading.

## Registration State

| MCP | Identifier | Endpoint | PlayMCP Status | Evidence |
|---|---|---|---|---|
| `디자인 개선 미리보기` | `designPreview` | `https://live-design-patch-mcp.vercel.app/mcp` | `심사 중` | Online, Tools 1 |
| `손그림 개념 튜터` | `sketchTutor` | `https://sketch-tutor-mcp.vercel.app/api/mcp` | `심사 중` | Online, Tools 4 |

`Player 예선 참여` was not submitted.

## Sketch Tutor Fields

| Field | Value |
|---|---|
| Repository | `https://github.com/cskwork/sketch-tutor-mcp` |
| Endpoint | `https://sketch-tutor-mcp.vercel.app/api/mcp` |
| MCP 이름 | `손그림 개념 튜터` |
| MCP 식별자 | `sketchTutor` |
| 인증 방식 | `인증 사용하지 않음` |
| 설명 | `개념 하나를 손그림 흐름도, 쉬운 설명, 근거 기반 자가채점 퀴즈가 담긴 자기완결 HTML 레슨으로 만들어 줍니다. LLM 호출 없이 구조화된 내용을 렌더링해 빠르고 안정적이며, 결과는 오프라인에서도 열립니다.` |
| 대화 예시 1 | `재귀를 손그림 레슨으로 만들어줘` |
| 대화 예시 2 | `이 본문으로 근거 퀴즈 만들어줘` |
| 대화 예시 3 | `초보자용 이진탐색 수업 만들어줘` |

Verified:

- `npm run typecheck` passed.
- Live Vercel MCP client connected.
- `tools/list` returned `example_lesson`, `explain_pedagogy`, `generate_grounded_quiz`, `render_lesson`.
- `generate_grounded_quiz` sample returned 1 kept / 1 dropped as expected.
- PlayMCP `정보 불러오기` loaded all four tools and parameter schemas.

Not verified in this run:

- `npm test`, because the sandbox reviewer blocked the write needed for the Vitest cache path.
- PlayMCP `AI 채팅` usage test.

## Live Design Patch Fields

| Field | Value |
|---|---|
| Repository | `https://github.com/cskwork/live-design-patch-mcp` |
| Endpoint | `https://live-design-patch-mcp.vercel.app/mcp` |
| MCP 이름 | `디자인 개선 미리보기` |
| MCP 식별자 | `designPreview` |
| 인증 방식 | `인증 사용하지 않음` |
| 설명 | `웹사이트 주소와 막연한 디자인 피드백을 받아 사이트 성격을 파악하고, 접근성 대비를 지키는 개선 방향을 실제 전/후 화면 PNG로 보여줍니다. Vercel 원격용 단일 도구라 PlayMCP에서 바로 테스트할 수 있습니다.` |
| 대화 예시 1 | `이 사이트를 더 고급스럽게 보여줘` |
| 대화 예시 2 | `AI 티 덜 나게 미리보기 해줘` |
| 대화 예시 3 | `브랜드 색 유지하고 개선해줘` |

Verified:

- `npm run typecheck` passed.
- `npm test` passed: 16 files, 58 tests.
- Live Vercel MCP client connected.
- `tools/list` returned `design_audit_and_preview`.
- Tool call against `https://example.com` returned text plus before/after PNG images.
- Structured result included `status: applied`, `contrast_pass: true`, `anti_slop_pass: true`.
- PlayMCP `정보 불러오기` loaded the tool and parameter schema.

## Remaining Work

- Add each MCP from `MCP 상세 미리보기` to `도구함`.
- Test through PlayMCP `AI 채팅`.
- Watch review result email or console status.
- After approval, switch visibility to `전체 공개`.
- Submit up to two approved MCPs through `Player 예선 참여` only after explicit approval.

