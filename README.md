# VFX Forge (flat version)

All files sit in one folder, so they can be uploaded straight from a phone.

- index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png: the editor app
- server.mjs, package.json: the server and the Claude MCP connector
- render.yaml: tells Render how to run it

Needs these settings on Render: MCP_SECRET (auto-made), ROBLOX_API_KEY, ROBLOX_USER_ID.
Claude connector URL: https://YOUR-APP.onrender.com/mcp/YOUR_MCP_SECRET
