# CLAUDE.md

Claude_usage: firmware that shows live claude.ai plan usage (5-hour session limit, weekly limit, usage credits) on a small touchscreen board. It calls an undocumented, unofficial claude.ai endpoint using the user's session cookie, polling every 5 minutes. Boards: Cheap Yellow Display (`cyd`), Elecrow CrowPanel Advance 7" (`crowpanel7`), Wemos D1 mini ESP32 clone with a 2.4" TFT shield (`d1mini`). Public repo, MIT. `README.md` and `firmware-direct/README.md` are the user docs.

## Layout
- `firmware-direct/` - the PlatformIO project (run all `pio` commands from here). `src/AppLogic.*`, `ClaudeConfig.*`, `ClaudeSetupServer.*`, `ClaudeUsageClient.*`, `Kdf.*` are shared app logic; `main.cpp` (cyd), `main_crowpanel7.cpp`, `main_d1mini.cpp` are per-board bring-up, selected by `build_src_filter` in each env. `include/Version.h` holds `FW_VERSION`.
- `common/` - shared LVGL dashboard (`UsageDashboard`), ISO-8601 parsing, screenshot capture, boot logo; pulled in with `symlink://../common` (a PlatformIO library).
- `cookie-refresh/` - Windows helper (`refresh_cookie.bat` / `.py`) that sends a freshly copied cookie to the device. Cannot be fully automated because claude.ai blocks automated browsers.
- `docs/` - GitHub Pages: `flash.html` browser flasher, `cookie-guide.md`, and prebuilt images under `docs/firmware/<board>/` with a `manifest.json` each (committed on purpose; `.gitignore` exempts them from the `*.bin` rule).
- `.github/workflows/release.yml`, `CHANGELOG.md`.
- Some local-only folders (e.g. `api-usage/`, `codex-usage/`, `desktop/`) may exist untracked in a working copy; they are not part of the repo.

## Build / flash
- `cd firmware-direct && pio run -e cyd -t upload` (or `-e crowpanel7` / `-e d1mini`); `pio device monitor` for logs. `cyd_ota` and `crowpanel7_ota` envs upload over WiFi.
- `crowpanel7` needs a forked Arduino-ESP32 3.0.2 toolchain plus a prebuilt libs zip hosted in the TouchWifiProvisioner repo's `elecrow-libs-1` release; if that env fails to resolve packages, check those URLs first.
- LVGL must be 8.x. I found no automated tests; verification is flashing a board.

## Gotchas
- Security is the point of this project. The claude.ai session cookie is stored encrypted (AES-256-GCM, key from a user passphrase via PBKDF2, passphrase never written to flash), so the device boots locked after every power cycle by design. Do not add anything that stores the passphrase or cookie in plaintext, logs them, or commits them. TLS is validated against the ISRG Root X1 in `RootCA.h`; do not switch to `setInsecure()`.
- The setup page and `/update` run on plain HTTP on the LAN. The OTA envs in `platformio.ini` ship a placeholder OTA password that must be changed by anyone deploying; keep real passwords out of the repo.
- All boards share one mDNS/OTA hostname, so two devices on one network collide.
- The endpoint is undocumented and may change; keep polling conservative (`POLL_INTERVAL_MS` in `AppLogic.cpp`).
- Version appears in several places that must be bumped together: `firmware-direct/include/Version.h`, each `docs/firmware/*/manifest.json` "version", and the newest `CHANGELOG.md` entry.

## Release
- Tags look like `v0.9.44`. Pushing a `v*` tag runs `release.yml`, which publishes a GitHub Release from the matching `## [x.y.z]` CHANGELOG section and fails if there is none. The workflow does not build firmware; the flash-page binaries in `docs/firmware/` are committed separately. I did not find how they are regenerated, so ask before assuming.
- Do not tag or publish a release unless asked.
