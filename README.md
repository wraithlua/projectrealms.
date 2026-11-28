# Project Realms — Netlify

A static black-and-purple loader portal with a Netlify Functions API.

## Deploy from GitHub (Android Chrome)
1. Extract this ZIP on your Android tablet.
2. Open your GitHub repository and upload the **contents** of the extracted `project-realms-netlify-ready` folder to the repository root. Do not upload the ZIP itself or the outer folder as a nested folder.
3. In Netlify, choose **Add new project → Import an existing project**.
4. Connect GitHub and select your repository.
5. Confirm the settings:
   - Build command: leave blank
   - Publish directory: `public`
   - Functions directory: `netlify/functions`
6. Deploy.

The included `netlify.toml` already configures these paths and rewrites `/api/*` to the function.

## API routes
- `GET /api/health`
- `GET /api/status`
- `GET /api/script/info`
- `GET /api/script/latest`

## Publish an update
Replace `scripts/latest.lua` with code you own or are authorized to distribute, update `version` and `updated` in `scripts/metadata.json`, then commit to GitHub. Netlify will redeploy.

The included Lua file is a harmless placeholder. This project is a delivery website/API template, not an executor. Follow Roblox platform rules and distribute only code you are authorized to share.
