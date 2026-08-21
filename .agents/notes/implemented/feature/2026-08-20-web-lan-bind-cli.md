# Agent Note: Ship LAN `dsh web --host 0.0.0.0` without authentication

Status: implemented

English | [中文](2026-08-20-web-lan-bind-cli.zh.md)

## Problem

Operators need to open the Web UI from another device on the same network. The HTTP carrier, LAN URL line, and `/api` trust fence already implement all-interface bind, but an unauthenticated agent can run bash, so exposing that socket is a trusted-network choice rather than a default.

## Decision

`dsh web --host 0.0.0.0` is the explicit LAN opt-in. The default bind remains `127.0.0.1`. The CLI accepts only those two `--host` values and rejects any other address before the webserver row activates. The Web runtime derives non-loopback IPv4 literals into the `/api` trust fence and prints the first of them on the ready line. Local browser handoff still opens the loopback URL. There is no authentication layer. Privileged RPCs (native dialogs, the configuration plane, agent-preset authoring) stay loopback-only, as owned by the [browser-trust fence](../architecture/2026-07-28-api-browser-trust-boundary.md). The two listen modes remain the [bind-address contract](2026-07-22-web-bind-address.md).

## Alternatives considered

**Wait for an authentication layer before exposing `--host 0.0.0.0`.** Rejected because LAN use is a current operator path, the trust fence already names derived LAN IP literals, and authentication remains deferred work on the connection README.

**Accept `--host <lan-ip>` as a third listen mode.** Rejected because the CLI's network contract stays the two values the webserver schema already admits: loopback and all-interfaces.

**Add a `--lan` boolean.** Rejected because `--host 0.0.0.0` names the resulting socket without a second term.

## Consequences

Operators on a trusted network run `dsh web --host 0.0.0.0` and open the printed LAN URL. Untrusted networks must not use that bind.

## Testing

The web-startup Loader composition publishes `--host 0.0.0.0` and rejects any other host before consumers activate. The built CLI help names the all-interfaces example and treats `--host 192.168.1.5` as a usage error that starts no server. The assembled `dsh web` snapshot boots `--host 0.0.0.0 --no-open` and prints the loopback URL, plus a LAN URL when the machine has a non-loopback IPv4 address.
