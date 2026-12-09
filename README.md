# Scalekit FastAPI example: browser → Scalekit SSO

A Python FastAPI app that signs a user in with Scalekit SSO and shows their profile in the bundled React UI. Scalekit handles login, so the code never stores a token.

**Apps:** this app · **Scalekit:** SSO, sessions

## Run it with your agent

Paste this into your coding agent (Claude Code, Codex, Cursor…). It clones the repo if you haven't:

```text
Run the Scalekit example at https://github.com/scalekit-developers/scalekit-fastapi-example.
If the current folder isn't this example in a clone of that repo, run
`git clone --recurse-submodules https://github.com/scalekit-developers/scalekit-fastapi-example.git` and `cd scalekit-fastapi-example`.
Then install Scalekit's setup skill there with
`npx skills add scalekit-inc/authstack --skill setup-saaskit`,
and follow "How to run this example" in that folder's AGENTS.md.
```

Your agent asks you to paste your Scalekit API credentials into `.env` yourself, so they never pass through the chat.

**Expected result:** `POST /auth/login` returns a URL on your environment's `/oauth/authorize`. Open http://localhost:8080, sign in with any `@example.com` address, and complete Scalekit's SSO simulator. The app then shows the signed-in profile at `/profile`.

Your agent reads [`AGENTS.md`](AGENTS.md) for the connections, env vars, expected output, safe-first-run rules and gotchas.

## Prerequisites

- Python 3.11+ and a [Scalekit](https://scalekit.com) account
- Git, so the clone can bring in the `web` submodule (`shared-ui-for-examples`)

## Run it yourself

Clone the repo:

```bash
git clone --recurse-submodules https://github.com/scalekit-developers/scalekit-fastapi-example.git
cd scalekit-fastapi-example
```

1. In the Scalekit dashboard, open **Developers → Settings → API Credentials** and copy the environment URL, client ID and client secret. Under **Authentication → Redirect URLs**, add `http://localhost:8080/auth/callback`.
2. `cp .env.example .env` and paste the three Scalekit values. `AUTH_REDIRECT_URI` and `HOST` are already set. Each variable has a one-line comment.
3. Install and run:

   ```bash
   python3 -m venv .venv && source .venv/bin/activate
   pip install -r requirements.txt
   python3 main.py
   ```

4. Open http://localhost:8080. The page is the submodule's committed `web/build`.

## How it works

| Step | What happens | Scalekit call |
|---|---|---|
| 1 | `POST /auth/login` builds an authorize URL. Optional JSON fields `connectionId`, `organizationId` and `email` become `connection_id`, `organization_id` and `login_hint` | `get_authorization_url` |
| 2 | The browser signs in. Scalekit redirects to `GET /auth/callback` with a code | `authenticate_with_code` |
| 3 | The app stores the user and redirects to `/profile` | |

The client is constructed at import and fetches a client-credentials token before the server listens. Scopes are the SDK default: `openid profile email`.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Import fails with a token or connection error | Paste real API credentials into `.env`. Placeholders cannot boot this app |
| `redirect_uri` mismatch | The dashboard URL, `AUTH_REDIRECT_URI` and the request must all be `http://localhost:8080/auth/callback` |
| Blank page at `/` | Re-clone with `--recurse-submodules` so `web/build` is present |

## Files

`main.py` (API and static UI) · `.env.example` · `web/` (React UI submodule; the app serves `web/build`)

SDK: `scalekit-sdk-python` 2.26+
