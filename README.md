# Jules MCP Server

`jules-mcp-server` is a standalone MCP server that talks directly to the Jules REST API.

It works with MCP clients like Codex and OpenCode without requiring the local `jules` CLI.

## Features

- Lists Jules sources and sessions
- Gets source and activity details
- Creates sessions (with deterministic branch requirements)
- Gets session state and activities
- Sends follow-up prompts and approves plans
- Waits for terminal states with polling helper
- Summarizes session result, including PR URL when available

## Requirements

- Node.js 20+
- Jules API key (`JULES_API_KEY`)

## Setup

```bash
npm install
npm run build
```

Set environment variables:

```bash
export JULES_API_KEY="your-key"
export JULES_API_BASE_URL="https://jules.googleapis.com"
export JULES_API_VERSION="v1alpha"
```

## Running

```bash
npm run start
```

## Tool Surface

- `jules_list_sources`
- `jules_get_source`
- `jules_list_sessions`
- `jules_create_session`
- `jules_get_session`
- `jules_list_activities`
- `jules_get_activity`
- `jules_send_message`
- `jules_approve_plan`
- `jules_wait_for_session_state`
- `jules_get_session_result`

## Defaults and Constraints

`jules_create_session` defaults:

- `requirePlanApproval`: `false`
- `automationMode`: `AUTO_CREATE_PR`

Required for reliable create-session requests:

- `sourceResourceName` format: `sources/<provider>/<owner>/<repo>`
- explicit `startingBranch` input (for example, `main`)

## Recommended Review Session Payload

```json
{
  "sourceResourceName": "sources/github/<owner>/<repo>",
  "startingBranch": "main",
  "automationMode": "AUTO_CREATE_PR",
  "prompt": "Review commit <sha> for bugs/regressions. Review-only, no code changes."
}
```

## Codex Integration

```bash
codex mcp add jules-api --env JULES_API_KEY="$JULES_API_KEY" -- node /absolute/path/to/dist/index.js
```

## OpenCode Integration

Add to OpenCode config JSON:

```json
{
  "mcp": {
    "jules-api": {
      "type": "local",
      "enabled": true,
      "command": [
        "bash",
        "-lc",
        "set -a; source \"$HOME/.config/opencode/env\"; set +a; exec node /absolute/path/to/dist/index.js"
      ]
    }
  }
}
```

## Development

```bash
npm run lint
npm run typecheck
npm test
npm run build
```

## Environment Variables

- `JULES_API_KEY` (required)
- `JULES_API_BASE_URL` (default: `https://jules.googleapis.com`)
- `JULES_API_VERSION` (default: `v1alpha`)
- `JULES_HTTP_TIMEOUT_MS` (default: `30000`)
- `JULES_POLL_INTERVAL_MS` (default: `5000`)
- `JULES_MAX_POLL_MS` (default: `600000`)
- `JULES_MAX_RETRIES` (default: `2`)

## Troubleshooting

- `INVALID_ARGUMENT` during `jules_create_session`:
  - Ensure `sourceResourceName` follows `sources/<provider>/<owner>/<repo>`
  - Provide `startingBranch` explicitly (for example, `main`)
  - Use `automationMode=AUTO_CREATE_PR`
