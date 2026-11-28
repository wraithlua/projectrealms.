# PROJECT REALMS

A black-and-purple futuristic glass UI for a Roblox Studio script and module library, with a Node.js API for catalog metadata and versioned source artifacts.

## Included
- Responsive frontend with library cards, status labels, details modal, and copy-source UI
- Express backend with health, catalog, script-detail, and protected artifact-update endpoints
- JSON catalog and example Luau ModuleScripts
- Admin upload endpoint protected by `ADMIN_TOKEN`

## Run locally
1. Install Node.js 18 or newer.
2. Open this folder in a terminal.
3. Run `npm install`.
4. Copy `.env.example` to `.env` and set a long random `ADMIN_TOKEN`.
5. Run `npm start`.
6. Visit `http://localhost:3000`.

The sample server does not load or execute Lua. It serves source artifacts for inspection and use in Roblox Studio projects you own or are authorized to develop. It intentionally does not include executor injection, exploit APIs, anti-cheat bypasses, or a third-party executor bootstrap.

## API
- `GET /api/health` — service health
- `GET /api/scripts` — public script metadata
- `GET /api/scripts/:slug` — metadata and source artifact
- `PUT /api/admin/scripts/:slug` — update an existing artifact (requires `x-admin-token`)

Example update request:

```bash
curl -X PUT http://localhost:3000/api/admin/scripts/realms-starter \\
  -H "Content-Type: application/json" \\
  -H "x-admin-token: YOUR_ADMIN_TOKEN" \\
  -d '{"version":"1.0.1","status":"online","source":"-- updated Luau source"}'
```

## Deploy
Deploy the Node app to a Node-compatible host such as Render or Railway. Set `ADMIN_TOKEN` in the host's environment variables. For persistent production storage, move the JSON catalog and artifact files to a database/object store; many ephemeral hosting filesystems reset on redeploy.
