# PlayMCP Registration Procedure

Use this as the operational checklist for each MCP server.

## 1. Define The Candidate

Write these fields before using the browser:

| Field | Required Decision |
|---|---|
| Service job | What user task this MCP handles |
| Endpoint | Public HTTPS MCP endpoint |
| Auth | `인증 사용하지 않음` unless the service truly requires auth |
| Name | Korean display name for PlayMCP |
| Identifier | Stable ASCII identifier |
| Description | Korean description focused on the user's result |
| Examples | Three natural Korean prompts |
| Image | Representative PNG/JPG for PlayMCP home and detail pages |

Reject candidates with hidden auth walls, private deployment protection, unstable endpoints, or vague "does everything" positioning.

## 2. Verify Locally

Read the repo first and prefer its existing scripts.

Typical checks:

```bash
git status --short
npm run typecheck
npm test
```

If the repo is not Node-based, use its equivalent type, test, and lint commands. Do not create new tooling just for registration unless current tooling cannot prove the server works.

## 3. Verify The Remote MCP Endpoint

Use the repo's existing live-check script when available. Otherwise run a small MCP client from a context where the MCP SDK is already installed.

Pass conditions:

- Client connects to the public endpoint.
- `tools/list` returns the expected tool names.
- One safe `tools/call` succeeds.
- No login, preview protection, or local-only URL is required.

Record the exact endpoint and tool list.

## 4. Prepare The Representative Image

PlayMCP requires a representative image for home and detail views.

Minimum bar:

- Clear service concept at thumbnail size.
- No secrets, personal data, or unlicensed third-party marks.
- File is available locally before opening the form.
- Filename identifies the MCP, for example `sketch-tutor-playmcp.png`.

If generating an image, keep it literal: show the real output or service concept. Avoid decorative abstract images that do not explain the MCP.

## 5. Register In PlayMCP

Open:

`https://playmcp.kakao.com/console`

Flow:

1. Click `새로운 MCP 서버 등록`.
2. Choose the authentication mode.
3. Fill the MCP endpoint.
4. Click `정보 불러오기`.
5. Confirm the rendered tool metadata:
   - tool count;
   - tool names;
   - descriptions;
   - parameter schemas.
6. Upload the representative image.
7. Fill name, identifier, description, and three examples.
8. Click `임시 등록` only when every required field is complete.

Stop on metadata-load failure. Fix the endpoint or schema, then restart the PlayMCP form.

## 6. Test In PlayMCP

From `MCP 상세 미리보기`:

1. Add the MCP to `도구함`.
2. Open PlayMCP `AI 채팅`.
3. Run one example prompt.
4. Confirm the tool is invoked and result quality is acceptable.

Record:

- prompt;
- tool called;
- result summary;
- latency if visible;
- failure message if any.

If the user already authorized review request and the only missing check is PlayMCP AI-chat testing, say that clearly before proceeding.

## 7. Request Review

Click `심사 요청` only after the authorized gate passes.

After clicking, record:

- status text, usually `심사 중`;
- Online/offline state;
- visible tool count;
- date;
- remaining follow-up.

Review can take several business days. Do not treat review request as approval.

## 8. After Approval

Only after approval:

1. Change visibility from `나에게만 공개` to `전체 공개`.
2. Copy the public detail URL.
3. Run one final public usage check.
4. Submit through `Player 예선 참여` only with explicit user approval.

Contest submission is a separate final state, not part of ordinary registration.

