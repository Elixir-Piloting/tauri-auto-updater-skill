---
name: tauri-auto-updater
description: >-
  Implement a complete Tauri v2 auto-updater in a Tauri desktop app — launch-time
  update check, an Update Now / Update Later prompt dialog, an active-downloads
  warning before installing, a Settings-page manual update card, an app:restart
  relaunch flow, the updater plugin config (endpoints, pubkey, installMode), and
  the minisign signing keys. USE THIS SKILL whenever the user asks to add
  auto-update, self-update, check for updates, an update dialog, an update.json
  manifest, the updater plugin, or "install updates automatically" in any Tauri
  v2 (Tauri 2.x) app — even if they don't explicitly say "updater" or "auto-update".
  Also use it when wiring manual "check for update" buttons in Settings for a Tauri app.
---

# Tauri v2 Auto-Updater

## How to use this skill

This skill contains a complete, verified implementation spec for adding a
Windows auto-updater to a Tauri v2 app, extracted from a shipped production app.
It is **self-contained**: follow it exactly, in order, and do NOT ask the user
clarifying questions. The only things to adapt are the explicitly-marked
project-specific values (the GitHub repo, the product name, the identifier, and
your own signing keypair — never reuse someone else's keys).

1. Read this whole file once.
2. Apply the sections in order: dependencies → config → crypto → Rust side →
   frontend components → flows.
3. Adapt every `<PLACEHOLDER>` / "YOUR_REPO" / "YOUR_PRODUCT_NAME" value to the
   user's actual project.
4. The release pipeline that publishes `update.json` is a separate skill
   (`tauri-release-command`) — if the user also needs `npm run release`, point
   them at it or load it.

---

## 1. What this builds

A Windows (NSIS) Tauri v2 app with two update paths backed by the official
`tauri-plugin-updater`:

1. **Automatic check on launch** — app calls `check()` on mount (skipped in
   dev). If a new version exists, it shows an `UpdateDialog` with **Update
   Now** / **Update Later**. Installing downloads the new installer, installs it
   (passive mode), and restarts the app.
2. **Manual check in Settings** — a "Version & Updates" card shows the installed
   version, runs `check()` on mount, and offers **Check again** and **Restart &
   install** buttons.

Plus a release pipeline (`npm run release`) that bumps the version, builds +
signs the NSIS installer, publishes it to a GitHub release, and writes an
`update.json` manifest that the app polls.

---

## 2. Required dependencies

**Rust (`src-tauri/Cargo.toml`)**
- `tauri-plugin-updater = "2"`

**JS (`package.json`)**
- `@tauri-apps/plugin-updater` (shipped as `^2.10.1`; use `^2` or newer)
- `@tauri-apps/api` `^2` (for `getVersion` and `emit`)

**Permissions (`src-tauri/capabilities/default.json`)**
- Add `"updater:default"` to the main window capability's `permissions` array.
  (In the reference repo it sits alongside `core:default`, `dialog:default`,
  `fs:default`, `opener:default`, `shell:default`.)

---

## 3. Required configuration

**`src-tauri/tauri.conf.json`**

- `version` must exist and match `package.json` and `Cargo.toml` (the release
  script keeps all three in sync).
- Bundle must target **NSIS only** (`"bundle": { "targets": "nsis" }`). No MSI /
  other installers — updater only works with the NSIS bundle and the passive
  installer.

```jsonc
"plugins": {
  "updater": {
    "endpoints": [
      "https://raw.githubusercontent.com/YOUR_REPO/master/update.json"
    ],
    "pubkey": "<base64 minisign PUBLIC key — see section 4>",
    "windows": {
      "installMode": "passive"
    }
  }
}
```

- `endpoints`: a raw URL to the committed `update.json` manifest. The reference
  repo uses `https://raw.githubusercontent.com/<org>/<repo>/master/update.json`
  (default branch is `master`; if yours is `main`, use `main`).
- `windows.installMode: "passive"` — the installer shows a small progress UI
  with no user interaction during install.

---

## 4. Required crypto ("crypts")

The updater uses **minisign** signatures (the same scheme Tauri v2 uses by
default). You need a keypair and a secret password.

### Keypair generation (one-time)

```bash
npm run tauri signer generate
```

Run from the project root; you supply a password once. It writes two files:
- a **private key** file (reference repo: `minisign-private.key`)
- a **public key** file (reference repo: `minisign-private.key.pub`)

### Where each piece goes

| Piece | Where it lives |
| --- | --- |
| **Public key** (base64 blob) | `src-tauri/tauri.conf.json` → `plugins.updater.pubkey` |
| **Private key** (file contents) | Never committed. Supplied at build time to the signer. |
| **Private key password** | Never committed. Supplied at build time to the signer. |
| Local secrets file | `.release-secrets.json` at repo root, gitignored: `{ "privateKeyPath": "C:\\absolute\\path\\minisign-private.key", "privateKeyPassword": "<password>" }` |
| `.gitignore` entries | `.release-secrets.json`, `minisign-private.key`, `minisign-private.key.pub` |

### How the release script consumes the keys

Order of precedence (first non-empty wins):
1. Env vars `TAURI_SIGNING_PRIVATE_KEY` (the **key file contents**, not a path)
   and `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`.
2. Fallback: the `.release-secrets.json` file — `privateKeyPath` (the script
   reads the file at that path and uses its contents as the key) and
   `privateKeyPassword`.

The signing env vars are then passed to **both**:
- `npm run tauri build` (so the build can sign the installer)
- `npm run tauri signer sign "<installer path>"` (the build does NOT reliably
  emit the `.sig`, so it is always stamped explicitly after the build)

### What the signature looks like

The signed installer produces a `.sig` file (minisign format). Its exact
contents are read and embedded verbatim (whitespace-trimmed) into `update.json`
as `platforms.<platform>.signature`.

### IMPORTANT

- Generate your OWN keypair — never reuse or copy another project's keys.
- The public key in `tauri.conf.json` MUST match the private key used to sign,
  or `check()` fails signature verification on every client.
- Do not write the private key or its password into any committed file. Keep
  them out of the repo; only the PUBLIC key goes into the repo config.

---

## 5. Rust side (`src-tauri/src/lib.rs`)

1. Register the plugin after the other plugins:

   ```rust
   .plugin(tauri_plugin_updater::Builder::new().build())
   ```

2. In `.setup(...)`, register an event listener that restarts the app when the
   frontend signals it:

   ```rust
   use tauri::Listener; // required import

   let app_handle = app.handle().clone();
   let restart_handle = app_handle.clone();
   app_handle.listen("app:restart", move |_| {
       let _ = restart_handle.restart();
   });
   ```

   The listener must use a **cloned** `AppHandle` inside the `move` closure, and
   call `restart()` on it. `AppHandle::restart()` performs the actual process
   relaunch after the new version is installed.

3. No custom updater invoke commands are needed — the plugin exposes its own
   `check` / `downloadAndInstall` to the frontend. (Do not confuse this with
   yt-dlp/ffmpeg binary updates — those are a SEPARATE feature, not part of the
   app auto-updater.)

---

## 6. Frontend components

Three pieces. The updater JS API is **always imported dynamically**
(`await import("@tauri-apps/plugin-updater")`) so it only loads when used.

### 6.1 `src/App.tsx` — automatic check on launch

State: `const [update, setUpdate] = useState<Update | null>(null);`

On mount (one `useEffect`):
1. `if (import.meta.env.DEV) return;` — **never run in dev**.
2. `const { check } = await import("@tauri-apps/plugin-updater");`
3. `const result = await check();`
4. If `result` is truthy (an update exists), `setUpdate(result)` — do **not**
   install automatically.
5. On any error: `console.error("[updater] check failed", e)` and continue
   silently (non-fatal; app keeps running).

Render `<UpdateDialog update={update} onClose={() => setUpdate(null)} />`
alongside the router. Passing `null` hides the dialog.

`check()` (the plugin) internally:
- Fetches the manifest from `endpoints` (first that succeeds).
- Compares `manifest.version` against the running app version.
- Verifies the manifest `signature` against `plugins.updater.pubkey`.
- Returns an `Update` object with `.version` (new), `.currentVersion`,
  `.downloadAndInstall()`.

### 6.2 `src/features/updater/UpdateDialog.tsx` — the prompt dialog

Props: `update: Update | null`, `onClose: () => void`.

- Renders `null` when `update` is null.
- When `update` becomes non-null, opens an **AlertDialog** (Radix
  `AlertDialog` primitive wrapped in a local UI component).
- Two internal states: `confirmActive: boolean` (whether the "downloads in
  progress" warning is shown) and `installing: boolean`.

**Main view:**
- Title: `New update available`
- Body: `You're on version {update.currentVersion}. Version {update.version} is available.`
- Buttons:
  - **Update Later** — outline variant → `onClose()` only. Nothing installed,
    nothing persisted. Next launch re-checks and re-prompts.
  - **Update Now** → `handleUpdateNow`:

**Update Now flow:**
1. Query the download queue (the app's `dataService.getQueue()`).
2. Filter it for active statuses `["Queued", "Downloading", "Merging", "Converting", "Paused"]`.
3. If any item is active → swap dialog content to a warning view:
   - Title: `Downloads are in progress`
   - Body: `Downloads in progress will be cancelled if you update now.`
   - Buttons: **Go back** (outline) / **Cancel downloads & Update** (destructive).
   - On confirm: cancel all downloads, then install.
4. Otherwise install directly: `await update.downloadAndInstall();`
5. `emit("app:restart")` → the Rust listener restarts the app into the new
   version.

**Error handling:**
- The queue query throws → `console.error("[updater] queue check failed", e)` and
  close the dialog.
- `downloadAndInstall()` throws → `console.error("[updater] install failed", e)`
  and close the dialog (stays on current version, no restart).
- All buttons disabled while `installing`.

**The queue contract:** the update flow only needs "is anything downloading
right now?" (active statuses) and "cancel everything". In a new project,
replace the reference's `dataService.getQueue()` / `cancelAllDownloads()` with
whatever the download subsystem exposes.

### 6.3 Settings page — "Version & Updates" card

A self-contained card rendered on the Settings page. State: `installed`,
`status` (`"idle" | "checking" | "available" | "current"`), `latest`, `busy`.

- On mount: `getVersion()` from `@tauri-apps/api/app` → `installed` (on error,
  null).
- On mount (separate effect): set `status = "checking"`, `await check()`; if
  update → `status = "available"`, store `latest = update.version`; else
  `status = "current"`. On throw → `status = "idle"`.
- **Check again** button → re-runs the same check.
- **Restart & install** button (shown only when `status === "available"`) →
  `await check()` again, `await update.downloadAndInstall()`, then
  `emit("app:restart")`. Sets `busy` while running; on throw sets
  `status = "idle"`.

Display:
- Title: `<PRODUCT_NAME> v{installed ?? "…"}`.
- Status line by state:
  - `checking` → `Checking for updates…`
  - `available` → `Update available: v{latest}`
  - `current` → `Up to date`
  - `idle` → `Version info unavailable`

---

## 7. The release pipeline (covered fully in the `tauri-release-command` skill)

This is what makes updates exist at all — it publishes the version + signature
the clients validate against. In short, `npm run release` does: dirty-tree guard
→ bump version in package.json / Cargo.toml / tauri.conf.json → build signed
NSIS → explicit `signer sign` → git commit/tag/push → GitHub release with `.exe`
+ `.sig` → `update.json` committed to the default branch. Load the
`tauri-release-command` skill for the exact script and every detail.

The manifest shape the release publishes (the app polls this):

```jsonc
{
  "version": "0.1.3",
  "notes": "Reel v0.1.3",
  "pub_date": "2026-08-12T11:16:53.278Z",
  "platforms": {
    "windows-x86_64": {
      "url": "https://github.com/YOUR_REPO/releases/download/v0.1.3/<PRODUCT>_0.1.3_x64-setup.exe",
      "signature": "<exact contents of the .sig file, trimmed>"
    }
  }
}
```

---

## 8. Complete end-to-end flows

### Flow A — Launch (automatic)

1. App mounts → `useEffect` in `App.tsx`.
2. `import.meta.env.DEV` guard → skip entirely in dev.
3. `check()` fetches `update.json`, verifies signature against the configured
   pubkey, compares versions.
4. If an update exists → `setUpdate(result)` → `UpdateDialog` opens with
   current vs latest.
5. **Update Later** → `onClose()`, nothing installed, nothing persisted;
   re-prompted on next launch.
6. **Update Now** → query download queue; if active downloads exist, warn and
   require confirmation (which cancels all downloads); then
   `downloadAndInstall()` (passive NSIS installer runs in the background) →
   `emit("app:restart")` → Rust listener → `restart()` → new version runs.
7. Any failure at any step is logged via `console.error` and is **non-fatal** —
   the app continues on the current version.

### Flow B — Settings (manual)

1. Open Settings → update card mounts → `getVersion()` (installed) and
   `check()` (latest) run.
2. Shows `<PRODUCT> vX.Y.Z` + status.
3. **Check again** → re-runs `check()` and updates status.
4. **Restart & install** (only when a newer version was found) →
   `downloadAndInstall()` → `emit("app:restart")` → restart. No download-queue
   warning on this path (the manual button implies user intent).

### Flow C — Release (publisher)

`npm run release [major|minor|patch]` → dirty-tree guard → bump all versions →
build signed NSIS → explicit `signer sign` → git commit/tag/push → GitHub
release with `.exe` + `.sig` → `update.json` committed to the default branch →
existing clients see it on next `check()`.

---

## 9. Gotchas (learned from the implementation)

1. **`tauri build` doesn't always emit the `.sig`** — always run
   `tauri signer sign` explicitly after the build, or `update.json` has no
   signature and clients fail validation.
2. **Dynamic import** the plugin JS API in every consumer so the updater chunk
   only loads when needed (`await import("@tauri-apps/plugin-updater")`).
3. **Dev guard** (`import.meta.env.DEV`) on the launch check — otherwise every
   dev session hits the manifest.
4. **Non-fatal failures** — check/install errors must never crash the app; log
   and degrade (dialog just doesn't open, status shows "unavailable").
5. **`app:restart` is the restart contract** — frontend emits, Rust restarts.
   Use a cloned `AppHandle` in the listener closure.
6. **Pubkey must match the signing key** — a mismatch fails signature
   verification on every client silently.
7. **NSIS only** — set `bundle.targets` to `"nsis"`; the updater does not work
   with other bundle targets (and `installMode: passive` is Windows-specific).
8. **Version lives in three files** (package.json, Cargo.toml, tauri.conf.json)
   — the release script syncs them; manual edits must keep them equal or
   `check()`'s version comparison is wrong.
9. **Manifest URL must be raw/plain HTTP-accessible** (raw.githubusercontent.com
   on the default branch). No auth, no redirect that breaks the client fetch.
10. **`Update Later` is stateless by design** — there is no "remind me" flag; the
    prompt simply returns every launch until the user updates. Do not add
    persistence.
