# Changelog

Changes of this fork against upstream
[`lejianwen/rustdesk-server`](https://github.com/lejianwen/rustdesk-server).

The upstream project keeps its own version history in its README and release
tags — this file only documents Softics-GmbH-specific additions.

## Unreleased

### Added

- **Admin-API (count-only)** — new HTTP endpoints on both hbbs and hbbr for
  operational monitoring without exposing personally-identifiable data:
  - `hbbs:21120`: `GET /health`, `GET /api/peers/count` (active peer count
    within a configurable heartbeat threshold).
  - `hbbr:21121`: `GET /health`, `GET /api/relay/count` (active paired relay
    sessions — lower bound, direct P2P is server-invisible).
  - Authentication via `X-Admin-Token` header with constant-time compare.
  - Opt-in: endpoints stay closed unless `ADMIN_API_TOKEN` is set.
  - Configurable threshold via `PEER_ACTIVE_THRESHOLD_SECONDS` (default 120).
  - `docker-classic/Dockerfile` exposes `21120` and `21121`.
- `NOTICE` file with Softics-GmbH copyright and upstream attribution chain
  (rustdesk/rustdesk-server → lejianwen/rustdesk-server → this fork).
- `README.md` Softics fork section at the top (English, fork purpose, image
  coordinates, AGPL-3.0 source-availability statement).
- `.github/workflows/softics-build.yml` — amd64-only CI that builds on every
  push to `main`, every PR, and every `v*` tag; publishes to
  `ghcr.io/softics-gmbh/rustdesk-server-ext` with `:latest`, `:sha-<short>`,
  and (on tag push) `:<version>` + `:<git-ref>` tags.

### Security

- **hbbs no longer aborts on a malformed `KeyExchange`.** Wrong key lengths or
  an invalid box made the handler panic; with `panic = 'abort'` in the release
  profile a single unauthenticated packet ended the whole process. The
  connection is now closed with a warning instead.
- **`RegisterPeer` over TCP/WebSocket is bound to the connection.** A stream
  connection may only move the address of an ID it has proven by a successful
  `RegisterPk` (uuid/pk) on that same connection; otherwise nothing changes and
  the client is asked for `RegisterPk`. Before, anyone sharing or spoofing a
  peer's IP could pull that peer's punch-hole and relay requests onto their
  own connection. UDP registration is unchanged.
- **`X-Real-IP` / `X-Forwarded-For` are only believed from loopback or private
  peers** on the WebSocket ports of hbbs and hbbr (new
  `TRUST_FORWARDED_HEADERS`, default `private`; `always` restores the old
  behaviour).
- **A WebSocket peer that stops reading no longer stalls delivery for
  everyone.** The global `ws_map` lock is held only for the lookup, not during
  the send; a sink that runs into the send timeout is dropped.
- The symmetric session key is no longer written to the debug log.
- Merged upstream `rustdesk/rustdesk-server` master up to `691a45e`: relay
  requests forwarded to the controlled peer no longer carry the controller's
  token, permission overrides or audit context (`a04cdde`); rustls 0.23.48 and
  crates.io `reqwest` 0.12 instead of the fork (`691a45e`).

### Fixed

- **WebSocket peers stay online** — hbbs now sends an empty heartbeat frame every
  10 s to peers registered over WebSocket and treats the client's empty reply as a
  keep-alive. Before, such a peer counted as online for only 30 s after registering,
  was disconnected, and came back about 60 s later ("Remote desktop is offline" for
  two thirds of the time). The peer's WebSocket sink now also stays registered after a
  punch-hole request was delivered, and `RequestRelay` is delivered over it as well.

### Changed

- **Upstream merge: `rustdesk/rustdesk-server` 1.1.16** (2026-10-27). The fork
  previously sat on an upstream snapshot from March 2025 (`c650217`). Relevant
  upstream changes now included:
  - **CVE-2026-30784** — UDP `PunchHoleRequest` is no longer handled by hbbs
    (unauthenticated reflection/amplification vector). Clients use the
    TCP/WebSocket path, which stays unchanged.
  - i32 overflow fix: peers offline for 24.9–49.7 days were wrongly reported
    online (#676). The fork's `peers_online_state()` helper was switched to
    `i64` accordingly.
  - `mio` 0.8.5 → 0.8.11 security update (#633).
  - Failed key authentication is logged with `warn` on hbbs and hbbr
    (fail2ban / CrowdSec friendly, #435).
  - New console command `punch-requests(pr)` listing recent punch-hole
    requests.
  - `ENV HOME=/root` in `docker-classic/Dockerfile` (rootless support, #612).
  - Crate version is now `1.1.16`.
- `libs/hbb_common` stays on `d6b1497` (newer than upstream's `83419b6`,
  required for the WebSocket support inherited from lejianwen).
- **Upstream merge: `rustdesk/rustdesk-server` master `680b603`**
  (2026-11-28, crate version `1.1.17`, not yet tagged upstream). Relevant
  upstream changes now included:
  - More UDP reflection/amplification hardening: UDP `PunchHoleSent` and
    `LocalAddr` are no longer handled by hbbs.
  - Message size limits on hbbs and hbbr (`MAX_MESSAGE_KB`, default 64 KiB on
    hbbs, #747), bounded punch-request log (`MAX_PUNCH_REQUESTS`, #713) and
    peer ID length limit. The fork's `handle_register_pk()` applies the same
    ID length limit on its UDP and TCP paths.
  - Relay UUIDs are validated before forwarding.
  - Deadlines for the WebSocket upgrade handshake (#722), stalled relay
    writes (#723) and console replies (#746, #717).
  - Relay waiter expiration after pair ID reuse (#721), forwarded WebSocket
    IPs keep the connection port (#725), IPv4 clients match the relay
    block/black lists in their IPv4 form (#748).
  - Key file is written with restrictive permissions (#705).
  - New `-b/--bind` option (`BIND`) to listen on a single interface, and
    `docs/environment-variables.md`.
  - protobuf 3.7.2 (#684).
- `libs/hbb_common` now follows upstream's pin `69cea8d`, which is a
  descendant of the fork's previous `d6b1497` and therefore still contains
  the WebSocket support.

### Removed

- Upstream deleted `.github/workflows/ghcr.yml`, `.github/workflows/test.yml`
  and the translated `README-DE.md` / `README-NL.md` / `README-TW.md`; the
  fork follows that deletion.
- Accidental `test_push.txt` left over from initial fork setup (PR #1).

### Preserved from upstream

Upstream workflows (`build.yaml`, `build-test.yaml`) and docker definitions
are kept unmodified to ease future upstream merges.
