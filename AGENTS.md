# AGENTS.md: Scalekit FastAPI example (scalekit-fastapi-example)

Python FastAPI app that signs users in with Scalekit SSO: `POST /auth/login` returns an authorize URL, and the bundled React UI shows the signed-in profile. Entry point: `main.py`.

## How to run this example
1. Install Scalekit's setup skill: `npx skills add scalekit-inc/authstack --skill setup-saaskit`, then read `.agents/skills/setup-saaskit/SKILL.md`. This example's code is complete, so the skill's part is the dashboard: where the API credentials live, and how to set up the redirect URI below. Step 2 is how the credentials reach `.env`.
   Done when: `.agents/skills/setup-saaskit/SKILL.md` exists.
2. Run `cp .env.example .env`. The developer pastes the three `SCALEKIT_` values into `.env` themselves. Ask them for the other values in the env table, and write those in.
   Done when: `diff <(grep '^SCALEKIT_' .env.example) <(grep '^SCALEKIT_' .env) | grep -c '^>'` prints 3 (all three changed from the samples) and every required variable has a value. These commands print counts only; values stay in `.env`.
3. The developer adds the Redirect URI below under Authentication → Redirect URLs in the Scalekit dashboard.
   Done when: they confirm it is saved.
4. Run the "Setup and run" commands, then open the login page.
   Done when: the output matches "Expected output". Give the developer the test login below.

When a run fails, give the developer the printed message and its next step. Fixes belong in their dashboard or `.env`; the code stays as cloned.

## Scalekit setup
| Setting | Value |
|---|---|
| Redirect URI | `http://localhost:8080/auth/callback` |
| Login request | `POST http://localhost:8080/auth/login {}` |
| Scopes | `openid profile email` |
| Test login | In a development environment, sign in with any `@example.com` email address. Scalekit's Test Organization sends it to the SSO simulator; fill in the form and submit |

No extra organization or SSO connection. A development environment already has a Test Organization on the SSO simulator. The login body may include `connectionId`, `organizationId` and `email` (all optional). They are sent as `connection_id`, `organization_id` and `login_hint`. The code sets no scopes: Python SDK 2.26 then sends `openid profile email`.

## Env vars (`cp .env.example .env`)
| Name | Where to get it | Required |
|---|---|---|
| `SCALEKIT_ENVIRONMENT_URL`, `SCALEKIT_CLIENT_ID`, `SCALEKIT_CLIENT_SECRET` | app.scalekit.com → Developers → Settings → API Credentials. The developer pastes these | yes |
| `AUTH_REDIRECT_URI` | Must match the Redirect URI above, including the port and path. The sample is already that URL | yes |
| `HOST` | Interface `uvicorn` binds. Sample `localhost`. The port stays 8080 | yes |

## Setup and run (from this folder)
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python3 main.py
```

## Expected output
`Uvicorn running on http://localhost:8080`. `POST /auth/login` with `{}` returns `{"url":"https://<your-env>/oauth/authorize?…"}`. Opening http://localhost:8080 and signing in follows that URL. After the simulator login, the app redirects to `/profile` and shows the user from `authenticate_with_code`.

The UI is the committed `web/build` from the `web` submodule. Clone with `--recurse-submodules`.

## Scalekit calls
`ScalekitClient(...)` (client-credentials token at construction), `get_authorization_url`, `authenticate_with_code`.

## How to adapt
- Add a scope: set `options.scopes` (a list) before `get_authorization_url`. Unset, the SDK sends `openid profile email`.
- Force an organization or connection: send `organizationId` or `connectionId` on `POST /auth/login`. `email` becomes `login_hint`.

## Gotchas
- `redirect_uri` mismatch: the Redirect URI in `.env` must match the dashboard entry exactly, including the port and path.
- `ScalekitClient` is built at import and requests a token. Placeholder credentials do not boot the app. Real API credentials have to be in `.env` before `python3 main.py`.
- Port 8080 is hard-coded in `uvicorn.run`. `HOST` changes the interface only.
