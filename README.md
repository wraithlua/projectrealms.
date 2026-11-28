# Project Realms

A responsive black-and-purple loader portal with a Node.js/Express script-delivery API.

## Included
- Responsive landing page with futuristic glass styling
- Live API status display
- Version and update metadata
- Script delivery endpoint: `/api/script/latest`
- Status endpoint: `/api/status`
- Release metadata endpoint: `/api/script/info`
- Render Blueprint configuration (`render.yaml`)

## Run locally
1. Install Node.js 18 or newer.
2. In this folder, run `npm install`.
3. Run `npm start`.
4. Open `http://localhost:10000`.

## Publish with GitHub and Render (Android tablet / Chrome)
1. Download and extract `project-realms.zip`.
2. Open GitHub in Chrome and sign in.
3. Create a new public or private repository named `project-realms`.
4. Upload the contents of this folder to the repository. Upload the files and folders themselves, not the ZIP file.
5. Open Render and sign in.
6. Choose **New + → Web Service**, connect GitHub, and select `project-realms`.
7. Use these settings:
   - Runtime: **Node**
   - Build Command: `npm install`
   - Start Command: `npm start`
   - Plan: Free (or a plan you prefer)
8. Click **Deploy Web Service**. When deployment succeeds, open the `onrender.com` URL.

Render can also read `render.yaml` as a Blueprint: choose **New + → Blueprint** and select the repository.

## API routes
- `GET /api/health` — health check
- `GET /api/status` — service status and current version
- `GET /api/script/info` — release metadata
- `GET /api/script/latest` — latest script as plain text

## Publish a script update
1. Replace `scripts/latest.lua` with a script you own or are authorized to distribute.
2. Update `version` and `updated` in `scripts/metadata.json`.
3. Commit the changes to GitHub.
4. Render automatically redeploys the connected branch when auto-deploy is enabled.

**Important:** This is a general-purpose delivery template, not an exploit executor. Use it only to distribute code you own or are authorized to share, and follow Roblox platform rules. Roblox does not support arbitrary `loadstring` execution in ordinary experience scripts.

## Notes
- The included Lua file is a harmless placeholder.
- The site derives its live endpoint from its current domain, so you do not need to hardcode your Render URL.
- Render free web services may spin down after inactivity and take a little time to wake up.
