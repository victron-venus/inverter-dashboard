# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.8.37] - Unreleased

### Changed

- ci: render the toolkit pin at ff76c053 (#475)
- ci: render the toolkit pin at 20b6abe6 (#474)
- ci: render the toolkit pin at 7bfbe9d9 (#473)
- ci: render the toolkit pin at 909a3f8a (#472)
- ci: render the toolkit pin at 231c9f82 (#469)
- ci: render the toolkit pin at 15f3990e (#468)
- ci: render the toolkit pin at d6d58413 (#467)
- ci: render the toolkit pin at 9b25982f (#466)
- ci: render the toolkit pin at e85d150a (#464)
- ci: prove Safari fixture trust removal by outcome, not by the trust round-trip (#463)
- chore(deps): update application dependencies (#462)
- ci: render the toolkit pin at f10f62fe (#461)
- chore(deps): update application dependencies (#460)
- chore(deps): update github actions and reusable workflows (#457)
- ci: render the toolkit pin at e8b0536b (#459)
- chore(release): base version 1.8.35 → 1.8.36 for the 2026-12-20 publication (#458)
- ci: render the toolkit pin at cb4d137b (#456)
- ci: render the toolkit pin at f54b96a9 (#455)
- ci: render the toolkit pin at 16fa162d (#454)
- ci: render the toolkit pin at 938ad185 (#453)
- ci: render the toolkit pin at fb307909 (#452)
- ci: render the toolkit pin at ef16a77c (#451)
- ci: render the toolkit pin at 9a977edb (#450)
- ci: render the toolkit pin at 519b64d2 (#449)
- ci: render the toolkit pin at 4f9519d2 (#448)
- ci: render the toolkit pin at 193c1c98 (#447)
- ci: render the toolkit pin at 5dbab6f5 (#446)
- ci: render the toolkit pin at 83e3e723 (#444)
- ci: render the toolkit pin at 6340be59 (#443)
- ci: render at toolkit 89b4bf4a (#442)
- chore(deps): update github actions and reusable workflows (#440)
- scorecard: build the scanner with the Go the adapter requires (#439)
- chore(deps): update github actions and reusable workflows (#438)
- ci: render at toolkit 4ca9fd7b (six-tier runner ladder) (#437)
- ci: re-vendor onto the 955981c5 toolkit and its bundles (#436)
- ci: re-vendor onto the f4e4630b toolkit and its bundles (#435)
- ci: pin the runner ladder to dcfc971a (#434)
- ci: keep the browser qualification callers at the rendered revision (#433)
- ci: re-render the release engine at the merged toolkit revision (#432)
- chore(deps): update application dependencies (#430)
- ci: pin the runner ladder to 70e50681 (#431)
- ci: pin the runner ladder to the merged toolkit revision (#429)
- chore(deps): update github actions and reusable workflows (#425)
- ci: unify the toolkit pin on one revision (#428)
- chore(deps): update application dependencies (#427)
- ci: pin the runner ladder at 3212794 (#426)
- chore(ci): move the toolkit pin to 4978df4 (#424)
- fix(sonar): use the shell rule repository in the multicriteria entries (#423)
- chore(sonar): drop a multicriteria entry that can never match (#422)
- ci: point the runner ladder at the revision that cancels only stuck tiers (#421)
- chore(ci): render the release tooling from the current toolkit revision (#420)
- ci: install the coverage job's tools from the lock (#419)
- ci: move the vendored toolkit files to the current revision (#418)
- ci: align the remaining toolkit callers with the recorded revision (#417)
- ci: move the browser-engine caller onto the recorded toolkit revision (#416)
- ci: declare the single-entry release queue and re-render the toolkit (#415)
- chore(ci): retarget local workflow toolkit pins to current revision (#414)
- ci: declare the single-entry release queue and re-render the toolkit (#413)
- ci: declare the single-entry release queue and re-render the toolkit (#412)
- ci: declare the single-entry release queue and re-render the toolkit (#411)
- and 542 further commit(s) between `v1.8.36` and the default branch.

### Upgrade

TODO(release-owner)

### Security

TODO(release-owner)

## [1.8.36] - 2026-12-21

### Added

- raise the base version to 1.8.36 so the next publication can be cut; the tree is unchanged from the 1.8.35 release apart from the version line.

### Upgrade

No configuration or data migration is required. Use the existing update procedure and retain the previous release for rollback.

### Security

No security-relevant input changes: certificate and hostname verification stay enabled and the pinned dependency and image inputs are unchanged.

1.8.35] - 2026-11-07

### Added

- Bind release browser acceptance to the exact container artifact and its served
  frontend bytes; test real backend HTTP/WebSocket boundaries with isolated
  MQTT, gateway and Home Assistant fixtures before the wider browser matrix.
- Require a versioned set of 25 browser scenarios, including warning occurrence
  time, reconnect replay, External mode confirmation/rejection, Home/Water
  availability, appliance visibility, six languages, timezones and touch input.
- Preserve the per-target evidence and exact package identity as a checksummed
  release asset. RC uses all 35 targets; beta retains the five-target baseline.
- Add Service Worker lifecycle and native Safari smoke tooling, plus a separate
  reviewed device/OS-notification evidence contract. Engine tests and provider
  acceptance never count as observed native notification delivery.

### Security

Keep authentication and TLS enabled when updating. The package qualification
requires rejection of unauthorized HTTP/WebSocket access, cross-origin sockets
and unconfigured control targets using isolated test peers. Preserve existing
private notification keys and subscriptions; never copy them into test fixtures.

### Upgrade

No configuration or data migration is required. These changes strengthen release
qualification; they do not change embedded frontend product bytes. Native-device
and system-notification acceptance must be recorded for the exact candidate
before stable approval; source/engine checks alone do not establish it.

## [1.8.34] - 2026-11-02

### Changed

- Update the reviewed runtime lock to FastAPI 0.162.0, pydantic-settings 2.16.2,
  websockets 17.4 and msgpack 1.2.4; update pytest to 9.2.0.
- Refresh the pinned shared workflows after the combined application,
  integration, security and five browser checks across Linux, Windows and macOS passed.

### Security

Dependency and application security checks passed for the combined updates.
Keep authentication and TLS enabled when updating existing installations.

### Upgrade

Use the existing package or container update procedure and retain configuration
and persistent data. This release introduces no data migration.

## [1.8.33] - 2026-10-27

### Changed

- Update the reviewed runtime lock to FastAPI 0.161.1, pydantic-settings 2.16.1
  and websockets 17.3 after the combined application and browser checks.

### Fixed

- Preserve native alert timestamps and local dismissals when the gateway sends
  a malformed notification section; valid empty snapshots still remove alerts.
- Keep malformed native notification leaves from disabling raw alarm fallback,
  and reject invalid alarm levels without discarding other valid readings.
- Preserve exact wire values for notification flags, severity and timestamps so
  fractional values cannot round into an acknowledgement or cleared alarm.
- Remove alarms that disappear from a complete gateway snapshot and replace
  raw fallback banners when native platform notifications become available.
- Clear previous-session notification fields on MQTT reconnect while retaining
  local dismissal identities, so new events cannot inherit old timestamps.
- Publish release assets through the existing draft ID and wait within a fixed
  deadline for required GitHub check metadata. Preserve source binding, refusal
  to retry uncertain writes and complete uploaded-byte verification.
- Keep the required aggregate check active after cancellation so unfinished
  validation cannot become a skipped passing requirement.

### Security

- Update setuptools to 84.2.1 and declare the packaging tooling constraints
  explicitly, covering the legacy wheel namespace-metadata path validation
  issue GHSA-xmj3-9gf7-h52w. Other third-party lock entries are unchanged.

### Upgrade

Use the existing package or container update procedure and retain configuration
and persistent data. This release introduces no data migration. Validate the
updated dependency environment through the normal health and connectivity
checks before replacing a working deployment; keep the previous package for
rollback.

## [1.8.32] - 2026-10-24

### Security

- Update the locked OpenTelemetry API to 1.45.1 to fix excessive CPU use when
  parsing untrusted W3C `tracestate` headers (GHSA-xcq7-p3pf-p88h). The dependency
  is shipped through FastAPI; other application dependency versions are unchanged.

### Upgrade

Use the existing package or container update procedure and preserve local
configuration and persistent data. No data migration is required. Continue to
apply request-header size limits at the reverse proxy; TLS verification and
access controls are unchanged.

### Changed

- Complete the browser test fixture's WebSocket close handshake, preserving valid
  client close metadata, and exercise close/reconnect across a real browser reload.
  Allow up to 30 seconds for hosted browser navigation while retaining the separate
  10-second application readiness checks and the full compatibility matrix.

## [1.8.31] - Unreleased

### Fixed

- Bound each complete IGW snapshot request to the existing 25-second deadline,
  including a response body that continues arriving slowly. A failed request
  marks the connection unavailable; the next normal poll can recover.
- Reject malformed Home Assistant entity documents through the existing poll
  failure path. Nonfinite numeric readings remain unavailable, and appliance
  durations accept only finite nonnegative seconds or valid `MM:SS` /
  `HH:MM:SS` values within JavaScript's exact integer range.

### Changed

- Embed the verified official Vue `v2.2.11-beta.1` preview without rebuilding
  its published assets. Recover silent WebSocket connections even while HTTP
  polling continues, retain fresh HTTP telemetry during socket recovery and
  expire that fallback when both transports stop delivering current data.
- Synchronize the six README translations and frontend provenance documentation;
  explicitly label historical screenshots and beta release boundaries.
- Update the reviewed dependency lock to aiohttp 3.14.5, FastAPI 0.143.3,
  pydantic-settings 2.16.0 and py-vapid 1.9.6.
- Refresh the SHA-pinned shared CI workflows and release toolkit.

### Upgrade

Use the documented installation or container update procedure for the chosen
channel. Beta releases are previews. Preserve local configuration, credentials,
stored settings, notification subscriptions and Kubernetes persistent volumes;
no data migration is required. Keep the previous immutable release available
for rollback.

### Security

Malformed state documents, including nonfinite JSON numbers, cannot renew Home
Assistant poll health. Invalid numeric readings are not exposed as JSON numbers.
Existing TLS verification, authentication and command permissions remain unchanged. Recovery does not
replay equipment commands. Source tests and publication do not establish
physical-device acceptance or operating-system notification delivery.

## [1.8.30] - 2026-10-18

### Fixed

- Import the verified Vue 2.2.10 dashboard release, which limits tariff cost intervals to 1–366 inclusive calendar dates across daylight-saving transitions and leap years.

### Changed

- Route Dependabot metadata approval through the trusted default branch while preserving the existing author and review policy.

### Upgrade

Use the documented upgrade procedure and preserve local configuration and data. No data migration is required. Keep the previous immutable release available for rollback.

### Security

The frontend import verifies the published source, manifest, receipt and archive bytes. Existing authentication and release-validation requirements remain in effect; publication does not establish physical-device acceptance.

## [1.8.29] - 2026-10-17

### Changed

- Embed the verified official Vue 2.2.9 stable distribution, with interface text in
  English, Russian, Ukrainian, German, French and Dutch. Localize dates, times,
  retained application errors and theme labels while keeping provider-supplied
  messages intact.
- Update the SHA-pinned shared CI and release toolkit used by the reviewed
  dependency maintenance changes.

### Fixed

- Wait for the loaded dashboard's expected telemetry and connected transport in
  browser acceptance checks, instead of waiting for background network traffic
  to stop. Public pages must expose their read-only marker and expected telemetry.
- Keep all eleven application scenarios and existing time limits. Add eight
  isolated browser controls that reject missing JavaScript, unavailable or
  incorrect telemetry and missing public-mode identification, while allowing
  noncritical requests to remain active, including when telemetry is requested
  before the noncritical request arrives.
- Run readiness controls sequentially in fresh browser contexts so deliberately
  pending requests cannot exhaust another control's shared connection pool.
  Preserve per-control traffic diagnostics on failure.
- Preserve official generated frontend assets during whitespace formatting and
  verify their published hashes through a Git checkout in every pre-commit run.

### Upgrade

Use the documented installation or container update procedure for the selected
release channel and retain the previous immutable release for rollback. Preserve local configuration, credentials
and existing Kubernetes persistent volumes; no configuration-format migration is
introduced. Reload the browser after updating to load the packaged interface.
Existing control permissions, connection settings and notification permissions
remain in effect. Verify the chosen language and live data on the deployment
before accepting it for normal use.

### Security

Import frontend files only from an explicit official release after verifying its
archive, file inventory and source-bound release metadata; do not substitute a
local frontend build. Synthetic browser-control pages are selected from fixed
HTML rather than interpolating request parameters, and unknown modes return 404.
These release and browser checks do not establish hardware acceptance or delivery
of operating-system notifications. Keep the deployment's authentication, network
isolation and independent equipment safeguards in place.

## [1.8.28] - 2026-10-14

### Changed

- Validate each public release candidate with bounded, network-isolated fuzz campaigns against its exact source revision.
- Require positive engine execution counts, instrumented production code and validated seed corpora; retain source-bound reports and diagnostic evidence.
- Run deterministic seed and configuration checks in ordinary CI without starting mutation campaigns on betas.

### Upgrade

Use the existing installation procedure, preserve local configuration and keep the previous accepted package for rollback. This maintenance release updates release validation and does not change the application configuration format. Deployment and applicable device or integration acceptance remain separate from publication.

### Security

RC publication rejects absent or invalid source-bound fuzz reports. The fuzz runner bounds corpus paths, file types and size. No application vulnerability or new target-device acceptance is claimed by these tooling changes.

## [1.8.27] - Development line

### Release candidate validation

- Require bounded fuzzing on public release candidates, with source-bound reports and retained diagnostics; beta and ordinary CI do not run mutation campaigns.

### Release overview

Provides a Python web dashboard for Victron telemetry and configured controls. The existing README documents configuration and external interfaces for this development line.

### Maintenance

- Publish reviewed release notes from the exact source commit used to build each candidate, preserving build provenance.
- Document contribution checks, confidential security reporting and the project-specific trust boundaries.
- Require complete Bandit scans with no unresolved findings; reject malformed or incomplete scanner output. Document narrowly reviewed tooling and synthetic-fixture exceptions.
- Reject updater pins containing Git options, refspecs or malformed references before invoking Git.

### Upgrade

Existing configuration and stored settings remain usable. UPDATE_PIN must identify one branch, tag or commit; Git options and refspec syntax are rejected. Self-update remains opt-in. Back up settings and follow the documented container or binary replacement procedure.

Home Assistant, gateway and update-metadata HTTPS connections now reject weak
certificate keys throughout their verified chains, including a 2047-bit RSA
trust anchor. Reissue affected private chains with RSA keys of at least 2048 bits
or supported stronger keys. Certificate and hostname verification remain required;
see [the TLS client policy](docs/tls-policy.md) for proxy and platform details.

The same minima now apply to MQTT TLS, Web Push, HTTPS health probes and the
built-in HTTPS server identity. Reissue weak server certificate chains before
startup; combined or separate PEM certificate/key files remain supported.

### Security

Use uv 0.12.18 for release builds, including Windows package installation, to
address [GHSA-2cv4-cqwr-gwf7](https://github.com/advisories/GHSA-2cv4-cqwr-gwf7).
Application dependencies and configuration are unchanged.

Check exact certificate-key sizes on the established TLS connection before
sending HTTP headers or bodies. This covers the HTTPX clients above and their
HTTPS proxies; it preserves the configured CA selection and proxy exclusions.
Intel macOS uses Apple's native certificate parser without adding a cryptography
package dependency. The change does not establish whole-project OpenSSF compliance.

Load the built-in server's certificate and private key from a checked snapshot
to prevent file replacement between validation and OpenSSL loading. Preserve
Web Push provider/DNS restrictions and MQTT CA selection while checking their
actual TLS connections before credentials or payloads are sent.

Private vulnerability reporting and response policy are documented in SECURITY.md. This maintenance update strengthens release evidence and review instructions; it does not replace deployment authentication, network isolation or independent equipment safeguards. No new project CVE is announced by these changes.

## [1.8.26] - Unreleased

### Fixed
- Preserve native Victron event times through MQTT and gateway replays, including
  late timestamp fields. Missing or invalid event times remain unknown.
- Refresh notification ages while idle and after returning to the page, with the
  exact local date and timezone available. Replayed history keeps its source time.
- Keep dismissed alarms hidden when incomplete or invalid timestamps are replayed,
  and reject fractional timestamp strings without rounding them into fresh events.

## [1.8.19] - 2026-09-11

### Fixed
- Restore standalone binaries for Linux x86_64, macOS Intel, macOS Apple Silicon,
  and Windows x86_64 with their runtime dependencies and embedded Vue interface.
- Preserve the application version in frozen binaries and publish ZIP archives
  with SHA256 checksums for each platform.

## [1.8.17] - 2026-09-11

### Changed
- **`GET /api/state`**: include live Cerbo/IGW tiles (`gt`/`tt`/`battery_*`/`solar_total`/`loads`/…)
  alongside health/gateway counters so monitors and SPA HTTP fallback can verify non-zero
  data without a WebSocket.
- Pin Vue SPA download in docker-publish to **inverter-dashboard-vue v2.1.7** (HTTP `/api/state` poll when WS silent).

## [1.8.16] - 2026-09-11

### Fixed
- Pin Vue SPA download in docker-publish to **inverter-dashboard-vue v2.1.5** (fixes live `ReferenceError: prodY is not defined` from undeclared DailyStats computed in v2.1.4).
- Ship embedded static SPA assets from Vue **v2.1.5** (`index-Bjn2Wdgo.js`).

## [Unreleased]

### Fixed
- **Cerbo MQTT abandoned when IGW configured**: data-source selection now
  mirrors inverter-desktop — MQTT-first when `MQTT_HOST` is set and the broker
  accepts TCP; IGW when MQTT is missing/unreachable; dual-path failover and
  recovery. mp ConfigMap sets `MQTT_HOST=""` so production stays IGW-only.
  Both may be configured together for local/dev.

### Added
- **Alert banners (IGW + MQTT)**: Venus-platform GUIv2 notifications
  (`platform/.../Notifications/<slot>/*`) drive the same `{id,level,title,body,source,ts}`
  banners as inverter-desktop. IGW snapshot `platform` leaves work without Cerbo MQTT;
  LAN mode also subscribes to platform topics (Alarms fallback when platform unseen).
  Banner **X** dismisses locally and acknowledges on Cerbo via IGW
  `acknowledge_all_notifications` or MQTT `AcknowledgeAll`.

- **Inverter-gateway (IGW) transport**: optional remote live telemetry via
  `GET /v1/snapshot` (Cloudflare Access + bearer), same pattern as
  inverter-desktop. Env: `GATEWAY_ENABLED`, `GATEWAY_URL`,
  `GATEWAY_ACCESS_CLIENT_ID` / `GATEWAY_ACCESS_CLIENT_SECRET`,
  `GATEWAY_API_TOKEN`, `GATEWAY_POLL_INTERVAL`. Coexists with Cerbo MQTT when
  both are configured (MQTT-first if reachable).
- k3s ConfigMap supports a deployment-specific gateway endpoint with
  `MQTT_HOST=""` (IGW-only); gateway credentials come from Secret
  `inverter-dashboard-gateway`.

### Fixed
- **PV inverters not filling solar total**: discover `N/.../pvinverter/...` like
  desktop (CustomName/Serial/L1|L2), sum into `pv_inverter_total` /
  `solar_total`, and publish Cerbo keepalive immediately on connect.
- **Version shows "Web Dev"**: read `VERSION` from package-adjacent /
  `/app/VERSION` paths used by non-editable Docker installs (was falling back
  to `dev`).
- **Header control flags missing / wrong source**: toggle and state use Cerbo
  MQTT `inverter/state.booleans` bare keys (desktop parity), never HA
  `input_boolean` / `binary_sensor` mirrors.
- **Top daily status row**: refreshed Vue SPA includes DailyStats; row stays
  visible when yesterday or forecast has data even if today is still 0.
- **Console panel removed** from the bottom of the dashboard.

### Fixed
- **Live telemetry zeros after MQTT_SLIM_STATE**: dashboard now reads Cerbo Venus
  MQTT (`system` / `battery` / `solarcharger` / `vebus` / `acload` / `pvinverter`)
  for grid, consumption, bank SoC, solar, setpoint/mode, and active loads — the
  same durable sources as inverter-desktop — instead of relying on slim
  `inverter/state` for those tiles. Daily solar / battery-out from the daemon
  still work.
- **Active Loads blink-and-clear**: slim `inverter/state` no longer replaces
  `current_state` wholesale; Cerbo acload maps are re-applied after each daemon
  tick, and load power updates always refresh the UI.
- MQTT message loop never connected: passing `tls_insecure` without an SSL
  context made paho raise `ValueError`, killing the loop task silently at
  startup. TLS params are now only passed when `MQTT_TLS` is enabled.

### Changed
- k3s ConfigMap supports a locally configured Cerbo broker and portal identifier
  for portal keepalive and water/EV mapping.
- Subscribes to `inverter/portal` and publishes `R/<portal>/keepalive`.

### Added
- **EV system via Cerbo MQTT** — `dbus-ev` / `dbus-evcharger` integration:
  - New `CERBO_PORTAL_ID` config subscribes to EV topics:
    - `N/<portal>/ev/<instance>/Soc` → `car_soc` (%)
    - `N/<portal>/ev/<instance>/Ac/Power` → `ev_power` (W)
    - `N/<portal>/evcharger/<instance>/Ac/Power` → `ev_charging_kw` (kW)
  - Config keys: `EV_INSTANCE` (default 22) and `EVCHARGER_INSTANCE` (default 40)
  - `MqttState.handle_ev()` decodes topics into the state payload;
    subscriptions added in `_subscribe_topics()`
  - WebSocket model `InverterState` already exposes `ev_charging_kw`,
    `ev_power`, `car_soc` fields — no UI schema change needed
  - New test file `tests/test_server_ev.py` covers all decode paths and
    instance/portal gating

### Changed
- **Water system migrated from Home Assistant to dbus-pump via Cerbo MQTT** (no HA):
  - New `CERBO_PORTAL_ID` config (+ `WATER_TANK_INSTANCE` / `WATER_PUMP_INSTANCE` /
    `WATER_VALVE_INSTANCE`, defaults 21/1/2) subscribes to
  - `N/<portal>/tank/<N>/Level` and `N/<portal>/pump/<N>/State`
  - `HA_WATER_VALVE_ENTITY` / `HA_PUMP_SWITCH_ENTITY` removed from site/local config;
    water keys are no longer overlaid from HA or zeroed when HA is down
- **EV terminology clarified**: `ev_charging_kw` (kW, from evcharger) vs
  `ev_power` (W, from vehicle); neither comes from HA sensor entities anymore.
  Update `local_config.example.py` comments accordingly — removed the stale
  "no D-Bus standard" note since `dbus-ev`/`dbus-evcharger` now publish these.
