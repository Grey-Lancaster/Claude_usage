# Changelog

All notable changes to this project are documented here. Format loosely
follows [Keep a Changelog](https://keepachangelog.com/).

## [0.9.48] - 2026-12-04

### Fixed
- WiFi setup: pressing Back while connecting no longer leaves the network list stuck on
  'Scan failed, retrying...' (TouchWifiProvisioner 1.7.2). The library is now pinned to that
  commit in `platformio.ini` instead of following its `main` branch, so a cached older copy
  can't be built by mistake.

### Changed
- The `cyd` and `d1mini` envs are pinned to pioarduino 54.03.21 (Arduino-ESP32 3.2.1,
  ESP-IDF 5.4.2), the platform the earlier images were built with. Unpinned, PlatformIO used
  whichever `espressif32` platform happened to be installed. The flash-page images in
  `docs/firmware/` are rebuilt for all three boards.

## [0.9.44] - 2026-08-17

### Changed
- Pulled in `TouchWifiProvisioner`'s connection-lifecycle Serial logging
  (already written upstream in that library, just never rebuilt against -
  the locally cached copy PlatformIO had pulled predated it). Logs
  scan/rescan results, connect attempts, disconnects, every 15s reconnect
  nudge, and reconnect success with SSID/IP/RSSI, all prefixed
  `[TouchWifiProvisioner]`.

### Investigating
- A CYD unit crashed again on v0.9.40, but with a different signature
  than the lock_init_generic abort that release fixed: `task_wdt: Task
  watchdog got triggered ... IDLE0 (CPU 0)`, backtrace entirely inside
  the WiFi driver's own task (`pm_tbtt_process` /
  `wDev_DiscardFrame` / `pp_timer_do_process` / `ppTask`). The serial log
  showed a 4+ hour silent gap overnight, spanning a ~3 AM router reboot -
  `pollUsage()` only runs while `TouchWifiProvisioner::isConnected()` is
  true, so the silence means the device genuinely saw itself as
  disconnected that whole time, far longer than the router's actual
  ~3-minute outage. The library's own reconnect loop nudges
  `WiFi.reconnect()` every 15s indefinitely, so a multi-hour stall points
  at the ESP32 WiFi driver itself getting stuck at a lower level, not a
  library logic bug - shipping the reconnect-lifecycle logging above so
  the next occurrence shows exactly when the link dropped and how the
  reconnect attempts actually behaved, instead of inferring it from a
  gap. Not fixed yet - no guessed fix shipped this release.

## [0.9.40] - 2026-08-15

### Fixed
- Root-caused the CYD crash properly this time - v0.9.32's mDNS-log-mute
  was a red herring: a second live serial capture caught an *identical*
  backtrace (same PC, same call chain) after it, and free-heap logging
  showed a completely flat heap for the 3h43m beforehand, ruling out
  gradual fragmentation. Checked ESP-IDF's actual `locks.c` source: the
  only abort in `lock_init_generic` is a failed semaphore allocation.
  newlib lazily creates a separate stdio lock per FreeRTOS task on first
  use - LWIP's own internal `tcpip_thread` had never logged anything
  before, so mDNS's routine "got a UDP packet" debug log was its first
  attempt ever. Both crashes landed within 2-3 seconds of a fresh
  `WiFiClientSecure` TLS handshake starting - mbedTLS's large transient
  handshake buffers created a momentary heap-pressure spike that starved
  that one small, unrelated allocation. Fix: force `tcpip_thread`'s lock
  into existence right after WiFi connects (via LWIP's own
  `tcpip_callback()`, running a single `printf()` on that exact thread)
  - on the still-pristine boot-time heap, long before the first TLS
  handshake ever starts. Once created, the lock is reused forever.

## [0.9.36] - 2026-08-08

### Added
- Physical BOOT button (GPIO0, all three boards): a short press opens
  an on-device System Info overlay (firmware version, IP, WiFi signal,
  free heap, uptime, account locked/unlocked/not-configured status,
  last boot reset reason); holding it 10 seconds wipes the WiFi
  credentials and the Claude account and reboots - a factory reset
  that still works even on a unit whose touchscreen is too broken to
  reach the on-screen Settings buttons. Ported from the same
  short-press/hold pattern in a separate Weather project.
- `firmware-direct/include/Version.h` - the firmware now knows its own
  version number (shown on the new System Info screen), not just the
  OTA manifest.json files.

## [0.9.32] - 2026-08-07

### Fixed
- Root-caused the intermittent "crash" reset reason a CYD unit was
  hitting after hours of uptime: a live serial capture caught a full
  backtrace showing `abort()` in ESP-IDF's `lock_init_generic`,
  triggered by the vendored mDNS component's own internal debug
  logging (from the background LWIP thread, not this project's code)
  failing to lazily allocate a lock - most likely because the heap had
  fragmented after many hours of the required fresh-TLS-connection
  design (see ClaudeUsageClient::fetch()) repeatedly allocating and
  freeing large mbedTLS buffers. Muted ESP-IDF's internal component
  logging (WiFi/mDNS/LWIP/etc via esp_log_level_set) to remove that
  specific trigger - none of this project's own Serial output goes
  through esp_log, so nothing is lost.

### Added
- Free-heap and largest-free-block logged on every poll, so a future
  crash can be correlated against the actual heap trend instead of
  guessing.

## [0.9.28] - 2026-08-03

### Added
- The lock screen now shows the ESP32's boot reset reason - e.g.
  "Locked (brownout (power dip)) - visit ... to unlock". The device
  relocks (in-RAM plaintext wiped) on every boot by design - there is
  no re-lock timeout - so a "Locked" screen you didn't trigger
  yourself means it rebooted; this makes it possible to tell whether
  that was a brownout, a crash, a watchdog reset, or a normal power
  cycle at a glance, without needing a serial cable.

## [0.9.24] - 2026-08-03

### Fixed
- The countdown label ("Next update in M:SS") was wide enough to wrap
  onto two lines inside its fixed-width box on CYD/D1 mini, once the
  status row actually became visible there. Shortened to "Next: M:SS" -
  wording only, no layout/alignment change, so CrowPanel7's 3-segment
  row is unaffected.

## [0.9.20] - 2026-08-03

### Fixed
- The on-device web setup page's "Upload & flash" button (firmware
  OTA update form) had no disable-on-submit guard, unlike the
  provision/unlock forms which already do this. On a slow upload,
  repeat clicks each fired a new `POST /update` while the first was
  still in flight - concurrent uploads left the device's
  `Update.begin()` in a stuck state and OTA updates failed with
  "Couldn't start (Update.begin() failed)" until a power cycle.
  The button now disables and reads "Uploading..." on the first click.

## [0.9.16] - 2026-08-03

### Fixed
- CYD/D1 mini (320x240): the status row ("Updated" / next-update
  countdown) was rendering entirely below the visible screen - header +
  the 3 meter cards alone already exceeded 240px of height at the
  padding/font sizes those boards shared with CrowPanel7's much taller
  display, and root's non-scrollable container silently clipped the
  rest. Tightened padding, bar height, and the gear button's size on
  the small-display layout path only (CrowPanel7 is untouched) to
  reclaim enough room for the status row to actually show.

## [0.9.12] - 2026-08-03

### Changed
- The mascot dance now runs for a full ~4 seconds (was under a second):
  oscillates several times before settling back to center, instead of a
  single quick shake

## [0.9.8] - 2026-08-02

### Added
- The header mascot now does a little shake each time an update lands

### Fixed
- The mascot animation originally rotated (transform_angle), but that
  flickered instead of rotating smoothly on real hardware - an LVGL 8.x
  rendering quirk with rotating an object that has children (the eyes).
  Switched to a horizontal shake (transform_translate_x), which renders
  correctly since translation doesn't hit the same clipping/layer edge
  cases rotation does.

## [0.9.4] - 2026-08-02

### Added
- `CHANGELOG.md` and a GitHub Actions release workflow - pushing a
  "vX.Y.Z" tag now auto-publishes a GitHub Release from that version's
  changelog section, no manual `gh`/web UI step needed

## [0.9.0] - 2026-08-02

First tagged release - this entry covers the project's full feature set
to date, not just recent changes.

### Added
- Three hardware-verified boards: Cheap Yellow Display (ESP32-2432S028R),
  Elecrow CrowPanel Advance 7" (ESP32-S3), and Wemos/LOLIN D1 mini + TFT
  2.4" Touch Shield (MH-ET LIVE MiniKit ESP32 clone)
- Encrypted-at-rest session cookie storage (AES-256-GCM, PBKDF2-derived
  key) - never written to flash in plaintext, device boots locked every
  power cycle
- On-device web setup page (`http://claudeusage.local/`, with a raw-IP
  fallback) for provisioning, timezone, firmware OTA updates, and a
  screenshot-capture endpoint
- One-click browser flashing page (esp-web-tools) for all three boards
- Live status row: "Updated", a countdown to the next poll, and (screen
  space permitting) uptime
- A small mascot wiggle animation on every successful update
- Retry logic for transient Cloudflare-flagged 401/403 responses before
  reporting a real "cookie expired" error
- Illustrated cookie-finding guide and cookie-refresh companion script

### Removed
- `firmware-relay` and `relay-server` (a variant where the cookie never
  touches the device) - built early on but never tested on real
  hardware; removed since `firmware-direct`'s encrypted, boots-locked
  storage already covers the threat model it existed for
