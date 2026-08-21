# Agent Note: LAN HTTP Web UI: insecure-origin RPC ids and trusted-host configuration

Status: implemented

English | [中文](2026-08-20-web-lan-insecure-origin-rpc.zh.md)

## Problem

`dsh web --host 0.0.0.0` prints a LAN URL for a headless host, but a browser opened at `http://<lan-ip>:3080` is not a secure context. `AbstractApiClient.mintRpcId` called `crypto.randomUUID()`, which those browsers omit, so the Models page failed with `crypto.randomUUID is not a function` before any RPC left the client. The generic Connection RPC path already minted ids with `crypto.getRandomValues()`. Even after ids minted, `settings.describe` / `credentials.*` / `llm.discoverModels` stayed loopback-only and the settings mirror used process-local `memory` on a non-loopback page, so the Models join still could not load Host configuration.

## Decision

Browser-side correlation ids use `randomUuid()` in `dsh-host-apiproxy` (`src/fetch/random-uuid.ts`): RFC 4122 version 4 bytes from `crypto.getRandomValues()`, which insecure HTTP origins expose. `AbstractApiClient.mintRpcId` and conversation draft-attachment ids use that helper. Configuration RPCs (`settings.describe`/`update`/`replace`/`mutate`, `credentials.describe`/`set`/`unset`, `llm.discoverModels`) follow the trusted-host `/api` fence like `llm.providers`. Native dialogs (`host.pickDirectory`, `host.openPath`, `settings.openDocument`) and agent-preset authoring stay loopback-only because they act on the host display or manage the roster a composition names. The settings mirror and every bound scope use Host persistence on LAN pages as well as loopback; `memory` remains only for tests and inert rows. `session.prompt` on the same trusted Host already runs bash, so pinning the configuration plane to loopback did not reduce host access for a `--host 0.0.0.0` deployment. Cross-origin stays 403 via Host/Origin. This amends the loopback configuration pin in the [config-plane boundaries note](../architecture/2026-07-30-config-plane-boundaries.md) and the [web configuration plane note](../architecture/2026-07-30-web-config-plane.md), and the LAN-bind consequence in the [LAN CLI note](../feature/2026-08-20-web-lan-bind-cli.md).

## Alternatives considered

**Keep configuration RPCs loopback-only and tell operators to SSH-tunnel for Settings.** Rejected because a headless `--host 0.0.0.0` operator has no loopback browser, and the Models page is the documented first-run key path.

**Unpin native dialogs and preset authoring too.** Rejected because those drive the host desktop or rearrange which plugins a session may mount as a roster-management gesture; LAN chat and model configuration do not need them.

**Keep `crypto.randomUUID` with a same-origin HTTPS reverse proxy.** Rejected because the shipped Web carrier is plain HTTP, and `getRandomValues` already solved the same gap for generic RPC.

## Consequences

A LAN browser on a trusted Host can load the provider directory, read and write settings and credentials, and discover models. API keys persist on the host. Opening `settings.yaml` on the host desktop and native directory/path dialogs still require loopback. Anyone who can reach the unauthenticated `--host 0.0.0.0` socket can already `session.prompt`; configuration RPCs no longer pretend otherwise.

## Testing

`AbstractApiClient` correlates `session.list` when `crypto.randomUUID` is absent. Connection generic RPC keeps the existing insecure-origin case. Conversation mints a draft attachment id from `getRandomValues` alone. Node-half HTTP asserts trusted-authority 404 (fence passed) on `settings.describe` / `credentials.describe` / `llm.discoverModels` and 403 on `settings.openDocument` and native/preset-authoring methods. The settings plugin reads Host settings when `isLoopback` is false.
