# NextHire Desktop Interview Guide

This document is an interview-focused, file-by-file technical walkthrough of the project.

## 1. System Overview

### What the app does
- Authenticates users with WorkOS (OAuth PKCE flow).
- Captures screenshots from the primary display.
- Saves screenshots and thumbnails to local disk.
- Shows a gallery UI with open/delete actions.
- Packages app for desktop distribution (Windows/macOS/Linux artifacts depending on build host).

### High-level runtime flow
1. Electron main process starts (`src/main.js`).
2. Main creates BrowserWindow and registers IPC handlers.
3. Renderer boots (`src/renderer/index.html` + `src/renderer/app.js`).
4. Renderer asks main for existing session and screenshot folder path.
5. User signs in -> main creates WorkOS auth URL -> opens browser -> callback returns -> main exchanges code and stores session.
6. Renderer receives auth event and switches from Login view to Dashboard.
7. User captures screenshots -> main captures via `desktopCapturer`, writes PNG + thumbnail, emits update event.
8. Renderer re-renders gallery cards from updated screenshot list.

## 2. Process Boundaries and Security

### Main process responsibilities
- Owns OAuth URL creation and code exchange.
- Owns secure session persistence.
- Owns filesystem and shell operations.
- Emits events to renderer.

### Preload responsibilities
- Exposes explicit, minimal API surface via `contextBridge`.
- Prevents direct Node access in renderer.

### Renderer responsibilities
- View state and DOM rendering only.
- Invokes main operations through preload API.

### Security controls
- `contextIsolation: true`, `nodeIntegration: false` in `src/main.js:125`.
- Renderer cannot directly access Node/Electron internals.
- Session payload encrypted with `safeStorage` when available (`src/auth/sessionStore.js:23`).

## 3. File Inventory and Purpose

- `src/main.js`: Electron lifecycle, OAuth callback routing, IPC handlers, callback server, watcher setup.
- `src/auth/workosAuth.js`: PKCE generation, callback validation, token exchange, session shaping.
- `src/auth/sessionStore.js`: Encrypted session storage adapter.
- `src/screenshot/screenshotService.js`: Capture/list/delete/open/watch screenshot files.
- `src/preload.js`: Safe bridge API (`window.nexthire`).
- `src/renderer/index.html`: UI structure.
- `src/renderer/style.css`: Full visual system and responsive rules.
- `src/renderer/app.js`: UI state machine, event handlers, rendering logic.
- `package.json`: scripts, dependencies, electron-builder config.
- `.github/workflows/release.yml`: Automated Windows EXE release on tags.
- `.env.example`: environment template.
- `.env`: local environment values (not committed).
- `.gitignore`: excludes secrets/build/cache files.
- `eslint.config.cjs`: lint rules.
- `build/generate-windows-cert.ps1`: self-signed cert generation for Windows code-signing.
- `build/sign-macos.sh`: ad-hoc macOS app signing helper.
- `build/README-signing.md`: signing instructions.
- `README.md`: project technical documentation.
- `package-lock.json`: dependency lockfile (auto-generated; not manually edited).

## 4. Line-by-Line Walkthrough

## `src/main.js`
- `src/main.js:1`: loads `.env` into process env.
- `src/main.js:3`: imports `http` for localhost callback server mode.
- `src/main.js:4`: imports `path` for file path joins.
- `src/main.js:5`: imports `spawn` to fallback-open browser with OS commands.
- `src/main.js:6`: imports Electron APIs (`app`, `BrowserWindow`, `shell`, `ipcMain`, `dialog`).
- `src/main.js:14`: imports auth orchestration functions.
- `src/main.js:20`: imports screenshot service operations.
- `src/main.js:30`: computes app protocol (`nexthire` by default).
- `src/main.js:32`: global window/callback runtime state holders.
- `src/main.js:36`: `getErrorMessage` normalizes unknown errors into strings.
- `src/main.js:48`: `getConfiguredRedirectUri` reads callback URI from env.
- `src/main.js:52`: `getHttpCallbackConfig` validates whether redirect URI is localhost HTTP(S).
- `src/main.js:78`: `openWithCommand` runs OS launcher command detached.
- `src/main.js:94`: `openUrlInSystemBrowser` tries `shell.openExternal` then platform fallbacks (`xdg-open`, `open`, `cmd /c start`).
- `src/main.js:118`: `createMainWindow` sets secure webPreferences and loads renderer.
- `src/main.js:138`: processes pending deep-link callback if app launched before window ready.
- `src/main.js:144`: `handleOAuthCallbackUrl` exchanges callback URL for session and emits `auth:changed`.
- `src/main.js:155`: catch path emits auth error and optionally shows error box.
- `src/main.js:171`: `setupHttpCallbackServer` starts localhost callback endpoint when env URI is localhost.
- `src/main.js:180`: rejects non-GET callback requests (`405`).
- `src/main.js:186`: rejects path mismatch (`404`).
- `src/main.js:192`: reconstructs callback URL and reuses common handler.
- `src/main.js:196`: returns success HTML page to browser.
- `src/main.js:206`: sanitizes and returns failure HTML page.
- `src/main.js:217`: callback server startup error is forwarded to renderer.
- `src/main.js:227`: server listen with startup log.
- `src/main.js:232`: `setupSingleInstanceLock` enforces single running instance.
- `src/main.js:239`: second-instance handler focuses existing window + processes deep link.
- `src/main.js:257`: `setupProtocolEvents` registers custom protocol handler.
- `src/main.js:264`: handles macOS `open-url` deep-link events.
- `src/main.js:275`: `setupIpcHandlers` registers all auth + screenshot IPC endpoints.
- `src/main.js:276`: `auth:get-session` returns persisted session.
- `src/main.js:278`: `auth:begin-sign-in` creates URL + attempts browser launch.
- `src/main.js:290`: `auth:sign-out` clears session.
- `src/main.js:295`: `screenshots:list` returns current gallery model.
- `src/main.js:297`: `screenshots:take` captures display and emits update event.
- `src/main.js:307`: `screenshots:delete` removes files and emits update.
- `src/main.js:317`: `screenshots:open` opens item in OS viewer.
- `src/main.js:322`: `screenshots:open-folder` opens screenshot folder path.
- `src/main.js:331`: `screenshots:folder` returns screenshot root path.
- `src/main.js:334`: `setupScreenshotWatcher` listens for disk-level changes and emits renderer updates.
- `src/main.js:342`: boot sequence starts only if lock is acquired.
- `src/main.js:345`: app-ready sequence creates window + IPC + watcher + callback server.
- `src/main.js:351`: handles Windows deep-link callback from launch argv.
- `src/main.js:364`: quits app when all windows close (except macOS default behavior).
- `src/main.js:370`: clean shutdown closes callback server and file watcher.

## `src/auth/workosAuth.js`
- `src/auth/workosAuth.js:1`: imports crypto for random OAuth state.
- `src/auth/workosAuth.js:2`: imports WorkOS SDK.
- `src/auth/workosAuth.js:3`: imports session store helpers.
- `src/auth/workosAuth.js:5`: legacy single pending auth holder.
- `src/auth/workosAuth.js:6`: map keyed by OAuth state for robust matching.
- `src/auth/workosAuth.js:7`: pending-auth timeout window.
- `src/auth/workosAuth.js:9`: `prunePendingAuth` removes stale state entries.
- `src/auth/workosAuth.js:18`: `getSinglePendingRecord` returns exactly one in-flight auth record if present.
- `src/auth/workosAuth.js:29`: `resolvePendingAuthForCallback` matches callback state safely, with single-pending fallback.
- `src/auth/workosAuth.js:49`: validates required `WORKOS_CLIENT_ID`.
- `src/auth/workosAuth.js:58`: reads redirect URI with protocol default fallback.
- `src/auth/workosAuth.js:62`: creates WorkOS client.
- `src/auth/workosAuth.js:66`: `buildSafeSession` normalizes user/token structure persisted to disk.
- `src/auth/workosAuth.js:87`: `createAuthorizationUrl` generates state + PKCE URL and stores verifier per state.
- `src/auth/workosAuth.js:111`: `parseCallbackUrl` validates callback query params (`code`, `state`, `error`).
- `src/auth/workosAuth.js:125`: looks up pending auth record based on callback state.
- `src/auth/workosAuth.js:138`: `exchangeCodeForSession` exchanges code for tokens using verifier and saves session.
- `src/auth/workosAuth.js:151`: clears pending state after successful exchange.
- `src/auth/workosAuth.js:159`: `signOut` clears auth memory and persisted session.
- `src/auth/workosAuth.js:165`: exports public auth module API.

## `src/auth/sessionStore.js`
- `src/auth/sessionStore.js:1`: imports `safeStorage` from Electron.
- `src/auth/sessionStore.js:3`: storage key name for auth session.
- `src/auth/sessionStore.js:5`: memoized async store instance holder.
- `src/auth/sessionStore.js:7`: dynamic-imports `electron-store` (ESM-compatible in CommonJS runtime).
- `src/auth/sessionStore.js:21`: `encodeSensitive` serializes + encrypts (if available), else base64 fallback.
- `src/auth/sessionStore.js:36`: `decodeSensitive` decrypts/deserializes safely with corruption guard.
- `src/auth/sessionStore.js:53`: `saveSession` writes encoded session.
- `src/auth/sessionStore.js:58`: `getSession` reads + decodes session.
- `src/auth/sessionStore.js:63`: `clearSession` removes saved session.
- `src/auth/sessionStore.js:68`: exports storage API.

## `src/screenshot/screenshotService.js`
- `src/screenshot/screenshotService.js:1`: imports fs/path/url and Electron APIs.
- `src/screenshot/screenshotService.js:6`: internal hidden thumbnail directory name.
- `src/screenshot/screenshotService.js:8`: watcher handles for live updates.
- `src/screenshot/screenshotService.js:11`: resolves screenshot root under user Documents.
- `src/screenshot/screenshotService.js:15`: resolves thumbnail root.
- `src/screenshot/screenshotService.js:19`: creates screenshot and thumbnail directories if missing.
- `src/screenshot/screenshotService.js:24`: `timestampPart` creates deterministic filename timestamp.
- `src/screenshot/screenshotService.js:34`: `toFileEntry` builds renderer-friendly metadata object.
- `src/screenshot/screenshotService.js:51`: `listScreenshots` returns sorted `.png` files newest-first.
- `src/screenshot/screenshotService.js:61`: `capturePrimaryDisplay` captures primary screen source.
- `src/screenshot/screenshotService.js:72`: throws if no screen source found.
- `src/screenshot/screenshotService.js:77`: throws if thumbnail capture is empty.
- `src/screenshot/screenshotService.js:81`: computes full and thumbnail output paths.
- `src/screenshot/screenshotService.js:85`: writes full PNG.
- `src/screenshot/screenshotService.js:87`: creates resized thumbnail and writes to hidden dir.
- `src/screenshot/screenshotService.js:96`: `deleteScreenshot` removes full + thumbnail files.
- `src/screenshot/screenshotService.js:113`: `openScreenshot` launches OS default viewer.
- `src/screenshot/screenshotService.js:122`: `startScreenshotWatcher` subscribes to folder changes.
- `src/screenshot/screenshotService.js:129`: debounce watcher events to avoid event storms.
- `src/screenshot/screenshotService.js:137`: `stopScreenshotWatcher` cleans watcher resources.
- `src/screenshot/screenshotService.js:147`: exports screenshot service API.

## `src/preload.js`
- `src/preload.js:1`: imports bridge and IPC renderer.
- `src/preload.js:3`: exposes `window.nexthire` API.
- `src/preload.js:4`: auth API methods (`beginSignIn`, `getSession`, `signOut`).
- `src/preload.js:8`: auth event subscription helper with unsubscribe closure.
- `src/preload.js:14`: screenshot API methods (`list`, `take`, `delete`, `open`, `openFolder`, `getFolderPath`).
- `src/preload.js:21`: screenshot update event subscription helper.

## `src/renderer/index.html`
- `src/renderer/index.html:1`: HTML document skeleton.
- `src/renderer/index.html:5`: viewport setup for responsive layout.
- `src/renderer/index.html:7`: includes `style.css`.
- `src/renderer/index.html:11`: decorative background layer.
- `src/renderer/index.html:13`: app shell root.
- `src/renderer/index.html:14`: login view with sign-in button and error text.
- `src/renderer/index.html:24`: dashboard view (hidden by default).
- `src/renderer/index.html:25`: top bar with user meta + sign-out.
- `src/renderer/index.html:34`: capture panel with folder path and capture action.
- `src/renderer/index.html:41`: saved screenshots section, count pill, open-folder action, gallery grid.
- `src/renderer/index.html:52`: capture countdown overlay.
- `src/renderer/index.html:56`: delete confirmation modal overlay.
- `src/renderer/index.html:67`: toast container.
- `src/renderer/index.html:70`: loads `app.js`.

## `src/renderer/style.css`
- `src/renderer/style.css:1`: CSS design tokens (`:root` variables for color/theme).
- `src/renderer/style.css:16`: global box sizing reset.
- `src/renderer/style.css:20`: body typography/background.
- `src/renderer/style.css:33`: atmospheric background radial layers.
- `src/renderer/style.css:40`: app-shell layout constraints.
- `src/renderer/style.css:47`: card glass styling.
- `src/renderer/style.css:54`: brand row/mark styling.
- `src/renderer/style.css:74`: centered login card layout.
- `src/renderer/style.css:86`: dashboard vertical layout.
- `src/renderer/style.css:92`: panel paddings and flex alignments.
- `src/renderer/style.css:109`: screenshot count pill style.
- `src/renderer/style.css:126`: responsive screenshot grid.
- `src/renderer/style.css:132`: screenshot card visuals + hover transitions.
- `src/renderer/style.css:150`: thumbnail button/image behaviors.
- `src/renderer/style.css:164`: metadata row styling.
- `src/renderer/style.css:182`: button variants (`primary`, `ghost`, `danger`).
- `src/renderer/style.css:215`: overlays for countdown/confirm.
- `src/renderer/style.css:227`: countdown number style.
- `src/renderer/style.css:234`: confirm dialog layout.
- `src/renderer/style.css:250`: toast host and toast style variants.
- `src/renderer/style.css:274`: utility hidden class.
- `src/renderer/style.css:278`: rise animation keyframes.
- `src/renderer/style.css:291`: mobile layout media query.

## `src/renderer/app.js`
- `src/renderer/app.js:1`: grabs all important DOM elements.
- `src/renderer/app.js:20`: renderer state (`currentSession`, pending delete target).
- `src/renderer/app.js:23`: error normalization helper.
- `src/renderer/app.js:35`: toast creation/removal helper.
- `src/renderer/app.js:46`: delete-confirm open/close helpers.
- `src/renderer/app.js:56`: pre-capture countdown overlay logic.
- `src/renderer/app.js:70`: date formatting helper.
- `src/renderer/app.js:75`: HTML escaping helper for safe template insertion.
- `src/renderer/app.js:84`: logged-in UI transition.
- `src/renderer/app.js:94`: logged-out UI transition.
- `src/renderer/app.js:100`: screenshot grid render pipeline.
- `src/renderer/app.js:111`: per-card creation and open action wiring.
- `src/renderer/app.js:133`: metadata and timestamp rendering.
- `src/renderer/app.js:140`: delete action wiring.
- `src/renderer/app.js:155`: `refreshScreenshots` fetches latest list.
- `src/renderer/app.js:160`: `bootstrap` loads folder/session and initial UI state.
- `src/renderer/app.js:174`: sign-in button handler starts OAuth.
- `src/renderer/app.js:182`: manual URL fallback if browser cannot open.
- `src/renderer/app.js:195`: sign-out handler resets UI and notifies.
- `src/renderer/app.js:203`: capture button handler runs countdown + capture.
- `src/renderer/app.js:220`: open-folder handler.
- `src/renderer/app.js:228`: confirm modal cancel handler.
- `src/renderer/app.js:232`: confirm modal delete handler with disabled state.
- `src/renderer/app.js:253`: auth state event handler from main process.
- `src/renderer/app.js:269`: screenshot update event handler.
- `src/renderer/app.js:275`: app bootstrap with top-level error fallback.

## `package.json`
- `package.json:1`: package metadata.
- `package.json:8`: Node engine constraint (`>=20.15.0`).
- `package.json:11`: run scripts (`dev`, `dev:clean`, `lint`, `build:*`).
- `package.json:20`: runtime deps (`@workos-inc/node`, `dotenv`, `electron-store`).
- `package.json:25`: dev deps (`electron`, `electron-builder`, `eslint`).
- `package.json:30`: electron-builder root config.
- `package.json:33`: output directory and build resources.
- `package.json:37`: packaged files include pattern.
- `package.json:41`: protocol registration for deep-link callback.
- `package.json:49`: Windows NSIS target and exe artifact naming.
- `package.json:60`: macOS DMG target and artifact naming.
- `package.json:73`: NSIS installer UX options.

## `.github/workflows/release.yml`
- `release.yml:1`: workflow name.
- `release.yml:3`: trigger only on semver-like tags (`v*.*.*`).
- `release.yml:8`: grants release write permission.
- `release.yml:11`: windows-latest runner.
- `release.yml:15`: checkout source.
- `release.yml:18`: setup Node 20 + npm cache.
- `release.yml:24`: install lockfile dependencies.
- `release.yml:27`: build windows installer via existing script.
- `release.yml:30`: upload `dist/*.exe` as workflow artifact.
- `release.yml:36`: publish GitHub release with generated notes and exe assets.

## `.env.example`
- ` .env.example:1`: WorkOS client identifier placeholder.
- ` .env.example:2`: OAuth redirect URI (`nexthire://callback` default).
- ` .env.example:3`: custom app protocol name.

## `.env`
- `.env:1-3`: your local environment values used at runtime.
- Important: keep `.env` private; it is already ignored by `.gitignore`.

## `.gitignore`
- `.gitignore:1`: ignores dependencies.
- `.gitignore:2-3`: ignores build output folders.
- `.gitignore:4-5`: ignores OS/log noise.
- `.gitignore:6`: prevents `.env` leakage.
- `.gitignore:7-8`: ignores coverage/editor local files.

## `eslint.config.cjs`
- `eslint.config.cjs:1`: flat-config export array.
- `eslint.config.cjs:3`: ignore generated folders.
- `eslint.config.cjs:6`: applies CommonJS settings to `src/**/*.js`.
- `eslint.config.cjs:10`: declares globals used in main/preload modules.
- `eslint.config.cjs:20`: renderer-specific lint block.
- `eslint.config.cjs:31`: renderer globals.

## Build and signing helper files

## `build/generate-windows-cert.ps1`
- `build/generate-windows-cert.ps1:1-5`: script parameters with defaults.
- `build/generate-windows-cert.ps1:7`: converts plaintext password to secure string.
- `build/generate-windows-cert.ps1:9`: creates self-signed code-signing cert.
- `build/generate-windows-cert.ps1:16`: exports PFX to file.
- `build/generate-windows-cert.ps1:18`: prints resulting env var commands.

## `build/sign-macos.sh`
- `build/sign-macos.sh:1-2`: strict shell mode.
- `build/sign-macos.sh:4`: validates app path arg.
- `build/sign-macos.sh:11`: ad-hoc signs app with `codesign -`.
- `build/sign-macos.sh:14`: runs `spctl` assessment (non-blocking).

## `build/README-signing.md`
- Documents windows self-sign flow, mac signing flow, expected outputs in `dist/`.

## `README.md`
- Project-level technical doc describing architecture, flows, setup, packaging, and troubleshooting.

## `package-lock.json`
- Auto-generated lockfile ensuring deterministic dependency graph.
- Interview note: do not hand-edit; regenerated by npm when dependencies change.

## 5. Critical Runtime Flows (Step-by-Step)

### OAuth flow sequence
1. Renderer click sign-in (`src/renderer/app.js:174`).
2. Renderer invokes preload auth API (`src/preload.js:5`).
3. Main handles `auth:begin-sign-in` (`src/main.js:278`).
4. Main generates PKCE URL (`src/auth/workosAuth.js:87`).
5. Main opens browser (`src/main.js:94`).
6. User authenticates and callback reaches app/custom server.
7. Main processes callback (`src/main.js:144`, `src/main.js:171`).
8. Auth module validates and exchanges code (`src/auth/workosAuth.js:111`, `src/auth/workosAuth.js:138`).
9. Session persisted encrypted (`src/auth/sessionStore.js:53`).
10. Main emits auth-changed event (`src/main.js:148`).
11. Renderer updates UI (`src/renderer/app.js:253`).

### Screenshot flow sequence
1. Renderer click capture (`src/renderer/app.js:203`).
2. Countdown runs (`src/renderer/app.js:56`).
3. Renderer invokes screenshot capture (`src/preload.js:16`).
4. Main handles `screenshots:take` (`src/main.js:297`).
5. Screenshot service captures primary display (`src/screenshot/screenshotService.js:61`).
6. Full image + thumbnail written (`src/screenshot/screenshotService.js:85`, `src/screenshot/screenshotService.js:91`).
7. Main emits updated list (`src/main.js:301`).
8. Renderer receives event and re-renders (`src/renderer/app.js:269`).

### Delete screenshot flow
1. User clicks card delete (`src/renderer/app.js:140`).
2. Confirm modal appears (`src/renderer/app.js:46`).
3. User confirms (`src/renderer/app.js:232`).
4. Main deletes file + thumbnail (`src/screenshot/screenshotService.js:96`).
5. Main emits updated list (`src/main.js:311`).
6. Renderer re-renders gallery (`src/renderer/app.js:269`).

## 6. What Interviewers Usually Drill Into

- Why preload bridge instead of direct Node in renderer?
- How OAuth state is protected against replay/stale callbacks?
- How Linux localhost callback fallback works and when it activates?
- Why dynamic import used for `electron-store`?
- How screenshot metadata is constructed and sorted?
- How race conditions are reduced (single instance lock, watcher debounce)?
- Why `.env` is ignored and `.env.example` is committed?

## 7. Ready-Made Talking Points

- "All privileged logic is in main process; renderer stays unprivileged through preload IPC only."
- "OAuth callback handling is centralized in `handleOAuthCallbackUrl`, used by both deep-link protocol and localhost callback server."
- "Session persistence uses Electron `safeStorage` encryption where available, with defensive decode fallback."
- "Screenshot list is source-of-truth from filesystem, not temporary renderer state, so app restart consistency is guaranteed."
- "Builds are automated via GitHub Actions tag workflow for Windows EXE release assets."

## 8. Fast Prep Checklist Before Interview

1. Run app once and rehearse sign-in + capture + delete flow live.
2. Keep this guide open and be ready to jump to specific file references.
3. Practice explaining `src/main.js`, `src/auth/workosAuth.js`, and `src/renderer/app.js` first (highest signal files).
4. Be ready to explain why Linux builds may output AppImage/snap while GitHub Actions builds publish Windows `.exe` installer.

## 9. Deep Call Graph (Who Calls What)

This section gives a strict invocation map so you can explain control flow precisely.

### App startup path
1. Node executes `src/main.js`.
2. `require('dotenv').config()` loads env values.
3. `setupSingleInstanceLock()` runs immediately.
4. If lock acquired, `setupProtocolEvents()` registers deep-link behavior.
5. `app.whenReady()` callback runs.
6. `createMainWindow()` creates renderer host.
7. `setupIpcHandlers()` registers all renderer-callable operations.
8. `setupScreenshotWatcher()` starts file watch for screenshot directory.
9. `setupHttpCallbackServer()` conditionally starts localhost callback server.
10. Optional `argvDeepLink` branch runs immediate callback processing.

### Sign-in invocation chain
1. User clicks `#signInBtn` in `src/renderer/app.js`.
2. Renderer calls `window.nexthire.auth.beginSignIn()`.
3. Preload maps this to `ipcRenderer.invoke('auth:begin-sign-in')`.
4. Main IPC handler calls `createAuthorizationUrl()`.
5. `createAuthorizationUrl()` creates OAuth `state`, PKCE verifier, and URL via WorkOS SDK.
6. Main calls `openUrlInSystemBrowser(url)`.
7. Browser authenticates user and returns callback URL.
8. Callback arrives via custom protocol (`open-url` / `second-instance`) or localhost callback server.
9. Main calls `handleOAuthCallbackUrl(callbackUrl)`.
10. `handleOAuthCallbackUrl` calls `exchangeCodeForSession(callbackUrl)`.
11. Auth module validates callback and exchanges authorization code.
12. Auth module persists normalized session through `saveSession()`.
13. Main emits `auth:changed` with `{ session, error: null }`.
14. Renderer `onAuthChanged` updates UI to logged-in view.

### Screenshot capture invocation chain
1. User clicks `#takeShotBtn`.
2. Renderer runs `runCaptureCountdown(3)`.
3. Renderer calls `window.nexthire.screenshots.take()`.
4. Preload invokes `screenshots:take` in main.
5. Main handler calls `capturePrimaryDisplay()`.
6. Service calls `desktopCapturer.getSources` for `types: ['screen']`.
7. Service takes source `0`, writes full PNG and resized thumbnail.
8. Service returns metadata object via `toFileEntry()`.
9. Main emits `screenshots:updated` with `listScreenshots()`.
10. Renderer event handler re-renders grid.

## 10. IPC Contract Reference (Exact Behavior)

### Auth IPC
- Channel: `auth:get-session`
- Caller: renderer bootstrap and recovery logic.
- Response: `null` or session object `{ user, tokens, signedInAt }`.

- Channel: `auth:begin-sign-in`
- Caller: sign-in button click.
- Response shape:
`{ ok: boolean, opened: boolean, url: string, error: string|null }`
- Notes:
If browser open fails, `opened=false` and renderer shows manual URL fallback.

- Channel: `auth:sign-out`
- Caller: sign-out button.
- Response: `{ ok: true }`.

- Event: `auth:changed`
- Producer: main process after callback success/failure.
- Consumer: renderer.
- Payload shape:
`{ session: object|null, error: string|null }`

### Screenshot IPC
- Channel: `screenshots:list`
- Returns ordered list of screenshot entries.

- Channel: `screenshots:take`
- Returns newly created screenshot metadata entry.

- Channel: `screenshots:delete`
- Input: `fileName`.
- Returns updated full screenshot list.

- Channel: `screenshots:open`
- Input: `fileName`.
- Output: `{ ok: true }` on success or throws on failure.

- Channel: `screenshots:open-folder`
- Output: `{ ok: true }` or throws if OS open action returns error string.

- Channel: `screenshots:folder`
- Output: absolute screenshot root path.

- Event: `screenshots:updated`
- Triggered after capture/delete and via filesystem watcher.
- Payload: full list of screenshot entries.

## 11. Data Model Reference

### Session object (persisted)
- `user.id`: WorkOS user id.
- `user.email`: user email.
- `user.firstName`: optional first name fallback to empty string.
- `user.lastName`: optional last name fallback to empty string.
- `user.fullName`: derived display name.
- `tokens.accessToken`: OAuth access token.
- `tokens.refreshToken`: nullable refresh token.
- `tokens.accessTokenExpiresAt`: nullable expiry timestamp.
- `signedInAt`: ISO timestamp of local sign-in completion.

### Screenshot entry object
- `id`: same as `fileName`.
- `fileName`: `screenshot_YYYY-MM-DD_HHMMSS.png`.
- `filePath`: absolute path to full PNG.
- `createdAt`: ISO time based on filesystem birthtime.
- `thumbnailPath`: absolute path or `null`.
- `thumbnailUrl`: file URL used by renderer image source.

## 12. Error Handling Matrix

### OAuth startup errors
- Missing `WORKOS_CLIENT_ID` -> thrown in `getWorkosClientId()`.
- Browser launch failure -> `auth:begin-sign-in` returns `opened=false`.
- Renderer shows message with manual URL fallback.

### OAuth callback errors
- Callback contains `error` query -> throws in `parseCallbackUrl()`.
- Missing `code` query -> throws in `parseCallbackUrl()`.
- State mismatch/no pending attempt -> throws state validation error.
- Token exchange failure -> propagated from WorkOS SDK call.
- Main emits `auth:changed` with current session and `error` string.

### Screenshot errors
- No screen source -> throws `No display source found...`.
- Empty thumbnail -> throws `Failed to capture screenshot image.`
- OS open failure -> `shell.openPath` non-empty string thrown as Error.

### Watcher/server lifecycle errors
- Callback HTTP server bind failures are emitted to renderer as auth errors.
- `before-quit` closes server and watcher to avoid leaked handles.

## 13. Concurrency and Race-Condition Controls

- Single-instance lock prevents multiple app instances from conflicting on protocol callback handling.
- `pendingDeepLink` queues deep-link URL until window exists.
- `pendingAuthByState` map supports multiple in-flight auth attempts robustly.
- `prunePendingAuth()` removes stale auth states (10-minute window).
- `getSinglePendingRecord()` fallback handles browser callback oddities where only one attempt exists.
- Screenshot watcher uses debounce (120ms) to collapse event bursts.

## 14. Platform-Specific Behavior

### Linux
- Browser open fallback uses `xdg-open`.
- Localhost callback mode activates only for redirect URI using `http(s)` and host `localhost` or `127.0.0.1`.
- Build output generally includes Linux artifacts (`.AppImage`, optional snap if available).

### macOS
- Deep link callback path primarily through `app.on('open-url')`.
- Browser fallback command is `open`.
- Closing all windows does not quit app by default (`window-all-closed` branch).

### Windows
- Deep link callback often arrives via second instance args.
- Browser fallback command is `cmd /c start`.
- NSIS installer produced by Windows builds (`build:win`) or GitHub Actions windows runner.

## 15. Packaging and Release Internals

### `package.json` build block meaning
- `build.files`: only `src/**/*` and `package.json` are packaged.
- `asar: true`: app source is bundled into ASAR archive.
- `protocols`: registers custom URI scheme for OAuth callback.
- `win.target=nsis`: produces installer package.
- `win.artifactName`: controls installer output filename.
- `nsis.oneClick=false`: user can customize installation location.

### GitHub release automation
- Trigger: push tag matching `v*.*.*`.
- Runner: `windows-latest`.
- Build command: `npm run build:win`.
- Assets: `dist/*.exe` uploaded to workflow artifacts and GitHub Release.

## 16. Renderer State Machine (Interview Script)

### Initial state
- `currentSession = null`.
- Login view visible, dashboard hidden.

### Bootstrap transition
1. Request screenshot folder path.
2. Request session.
3. If session exists -> show dashboard and load screenshots.
4. Else remain on login.

### Auth transition
1. Sign-in button disables and text changes.
2. On auth success event -> show dashboard and refresh gallery.
3. On auth error event -> show error and re-enable button.

### Capture transition
1. Capture button disables.
2. Countdown overlay shown.
3. Capture invoked.
4. Success toast shown.
5. Button restored.

### Delete transition
1. User opens confirm overlay.
2. Confirm button disables during delete call.
3. On success close modal and toast.
4. On failure keep user informed via error toast.

## 17. Detailed Interview Q&A Prompts

### Why use `contextBridge`?
- It creates a narrow, auditable API between untrusted renderer code and privileged main process APIs.

### Why is `electron-store` dynamically imported?
- In this project runtime, direct `require()` caused ESM interop issues; async dynamic import resolves module format compatibility.

### Why keep screenshot list derived from filesystem?
- It avoids renderer-only in-memory drift and ensures restart consistency.

### Why keep both custom protocol and localhost callback support?
- Custom protocol is ideal for packaged apps; localhost callback improves reliability in some Linux dev environments.

### What secures OAuth callback correlation?
- Random state + verifier stored per auth attempt, validated on callback before token exchange.

## 18. Whiteboard-Ready Sequence Narratives

### OAuth success narrative (short)
- Renderer requests sign-in -> Main builds PKCE URL -> Browser auth -> Callback routed to main -> Main validates state and exchanges code -> Session encrypted and persisted -> Renderer notified and UI changes.

### Screenshot success narrative (short)
- Renderer initiates capture -> Main captures primary display -> Writes full and thumbnail files -> Emits updated list -> Renderer re-renders cards.

### Delete narrative (short)
- Renderer confirms delete -> Main removes files from disk -> Emits refreshed list -> Renderer updates grid and count.

## 19. Potential Improvement Backlog (Good to Mention)

- Add runtime schema validation for IPC payloads.
- Add stricter path validation in `openScreenshot(fileName)` and delete path handling.
- Add structured logging and redaction for auth errors.
- Add unit tests for callback parsing and state pruning logic.
- Add integration tests for renderer state transitions.
- Add support for selecting display source when multiple screens exist.

## 20. Final Interview Strategy

1. Start with architecture and process boundaries.
2. Walk through OAuth flow end-to-end with file references.
3. Walk through screenshot flow end-to-end with file references.
4. Explain race/error handling decisions.
5. Close with packaging/release pipeline and improvement ideas.
