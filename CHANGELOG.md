
## [Unreleased] - 2026-12-15

### Changed
- Lyria default is now `lyria-4` (48 kHz, 45 s to 5 min, $0.10 per request). Older Lyria names resolve to it;
  `lyria-3.5` stays selectable and is what the Vertex fallback uses, since Lyria 4 is not generally available there.
- The Lyria client pins `v1beta` and a 300 s timeout, both needed for Lyria 4.
- Requests under 45 s are raised to 45 s on Lyria 4, and 45 s is the default length.

### Fixed
- Music preview played the server's file path instead of the download URL.
- Genre, mood, tempo and instrument from the music page now reach the model.

## [Unreleased] — 2026-06-14

### Added
- Tauri CORS: 	auri://localhost, http://tauri.localhost, https://tauri.localhost in CORS origins
- Tauri CORS: _TAURI env var toggle with allow_origin_regex for secure WebView access
- build.ps1: auto-copy NSIS installer to dist/ on build
- CUA-NSIS: config-driven smoke test (`scripts/cua-smoke.py`, `scripts/cua-nsis-config.json`)
- CUA-NSIS: `just build-native` + `just cua-nsis-test` recipes
- CUA-NSIS: 11-phase smoke (install, launch, WebView OCR, feature route, diagnostics, uninstall)
- CUA-NSIS: local certification — all 11 phases pass locally (2026-06-14)

### Changed
- CORS: allow_origins=["*"] → explicit origins list for Tauri webview compatibility
# Changelog

## [0.1.0] — 2026-05-24

### Added
- Initial repo extracted from myai/projects/gemini_tools into fleet-conforming repo
- FastMCP 3.2 MCP server with 8 portmanteau tools (chat, image, video, music, speech, embeddings, status, Prefab card)
- FastAPI REST endpoints at /api/v1/* delegating to client libraries
- React MUI webapp with Vite dev server on port 11015
- Mock mode fallback for all services when GOOGLE_API_KEY/GOOGLE_CLOUD_PROJECT missing
- Settings page with API key persistence to server/settings.json
- Tauri 2.0 native desktop wrapper in native/
- Docker Compose deployment preserved from original
- 17 pytest backend tests (all MCP tools + API endpoints)
- 9 Playwright E2E tests (6 REST API + 3 frontend)
- Fleet start.ps1 pattern from email-mcp template
- just e2e recipe using fleet auditor script
- Fleet port registration at 11014/11015 in WEBAPP_PORTS.md
- Fleet starts bat at mcp-central-docs/starts/google-ai-start.bat

### Fixed
- Server lifespan crash (@contextlib.asynccontextmanager decorator)
- Mismatched client method names (generate → generate_image/generate_video/generate_music)
- health_check() → get_status() sync replacement
- Chat endpoint crash when model=None passed
- Session timeout in start.ps1 (Google SDK cold start 30-45s)
- Extra </div> in email-mcp auto-respond.tsx (related cascade fix)

### Fleet-wide
- playwright-audit.ps1 reusable E2E auditor in mcp-central-docs
- just-starts/ directory with 129 repo dashboard bat launchers
- e2e: recipe added to 20 webapp repos
- WEBAPP_PORTS.md start.ps1 pattern updated with correct Start-Job + param() pattern

