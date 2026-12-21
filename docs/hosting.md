# Hosting notes

Production deploys to Cloudflare Workers at [piano.codingagents.cc](https://piano.codingagents.cc). GitHub Actions CD (`.github/workflows/cd.yml`) builds, tests, and runs `wrangler deploy` on pushes to `main`.

## ChatGPT Sites (optional)

`.openai/hosting.json` declares optional Sites bindings (`d1`, `r2`) and the sheet-vision rate-limit KV id. The platform injects the project ID and real binding values at deploy time.

- Set `"d1": "DB"` to enable the D1 binding used by `db/index.ts`.
- `vite.config.ts` simulates declared bindings for local development.
- Generate Drizzle migrations after schema changes with `npm run db:generate`.

### Sign in with ChatGPT (optional)

Signed-in visitors arrive with `oai-authenticated-user-id` / `oai-authenticated-user-email` headers. Import the helpers from `app/chatgpt-auth.ts`:

- `getChatGPTUser()` for optional signed-in UI.
- `requireChatGPTUser(returnTo)` to redirect anonymous visitors to sign-in.
- `chatGPTSignInPath(returnTo)` / `chatGPTSignOutPath(returnTo)` for safe links. The `return_to` value is validated to be a same-origin relative path.

Dispatch owns `/signin-with-chatgpt`, `/signout-with-chatgpt`, `/callback`, the OAuth cookies, and identity header injection. Do not implement app routes for those reserved paths. Mark protected pages with `export const dynamic = "force-dynamic"`. SIWC establishes identity only; use server-side membership checks for authorization.

Routes that never call the helpers remain anonymous-compatible.
