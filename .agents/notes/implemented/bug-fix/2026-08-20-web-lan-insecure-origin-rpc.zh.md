# Agent Note: LAN HTTP Web UI: insecure-origin RPC ids and trusted-host configuration

Status: implemented

[English](2026-08-20-web-lan-insecure-origin-rpc.md) | 中文

## Problem

`dsh web --host 0.0.0.0` 会为无界面宿主打印局域网 URL，但在 `http://<lan-ip>:3080` 打开的浏览器不是安全上下文。`AbstractApiClient.mintRpcId` 调用了 `crypto.randomUUID()`，这类浏览器没有该函数，因此 Models 页在任何 RPC 发出之前就以 `crypto.randomUUID is not a function` 失败。通用 Connection RPC 路径已经用 `crypto.getRandomValues()` 签发 id。即使 id 能签发，`settings.describe`／`credentials.*`／`llm.discoverModels` 仍只限回环，且非回环页的 settings 镜像使用进程内 `memory`，因此 Models 联接仍然读不到 Host 配置。

## Decision

浏览器侧的关联 id 使用 `dsh-host-apiproxy` 中的 `randomUuid()`（`src/fetch/random-uuid.ts`）：从 `crypto.getRandomValues()` 取 RFC 4122 第 4 版字节，明文 HTTP 源会暴露该 API。`AbstractApiClient.mintRpcId` 与会话草稿附件 id 使用该助手。配置类 RPC（`settings.describe`／`update`／`replace`／`mutate`、`credentials.describe`／`set`／`unset`、`llm.discoverModels`）与 `llm.providers` 一样走 trusted-host `/api` 栅栏。原生对话框（`host.pickDirectory`、`host.openPath`、`settings.openDocument`）与 agent preset 创作仍只限回环，因为它们作用于宿主显示，或管理一份组装所点名的名单。settings 镜像与每个已绑定 scope 在局域网页上也使用 Host 持久化，与回环相同；`memory` 仅留给测试和无效行。同一受信任 Host 上的 `session.prompt` 已经能运行 bash，因此把配置面钉在回环并不能降低 `--host 0.0.0.0` 部署的宿主访问。跨源仍由 Host／Origin 以 403 拒绝。本决策修正[配置面边界 note](../architecture/2026-07-30-config-plane-boundaries.md)与 [Web 配置面 note](../architecture/2026-07-30-web-config-plane.md)中的回环配置钉扎，以及[局域网 CLI note](../feature/2026-08-20-web-lan-bind-cli.md)中的局域网绑定后果。

## Alternatives considered

**配置类 RPC 继续只限回环，让操作者 SSH 转发后再打开 Settings。** 不予采纳，因为无界面的 `--host 0.0.0.0` 操作者没有回环浏览器，而 Models 页是文档中的首次配置密钥路径。

**把原生对话框和 preset 创作一并解钉。** 不予采纳，因为那些操作驱动宿主桌面，或以名单管理姿态重排会话可挂载的插件；局域网对话和模型配置不需要它们。

**继续使用 `crypto.randomUUID`，改由同源 HTTPS 反向代理提供安全上下文。** 不予采纳，因为已交付的 Web 载体是明文 HTTP，而 `getRandomValues` 已经在通用 RPC 上解决了同一缺口。

## Consequences

受信任 Host 上的局域网浏览器可以加载提供方目录、读写 settings 与凭据，并发现模型。API 密钥持久化在宿主上。在宿主桌面打开 `settings.yaml` 以及原生目录／路径对话框仍要求回环。能触达未认证 `--host 0.0.0.0` 套接字的调用方已经可以 `session.prompt`；配置类 RPC 不再假装并非如此。

## Testing

`AbstractApiClient` 在缺少 `crypto.randomUUID` 时仍能关联 `session.list`。Connection 通用 RPC 保留已有的非安全源用例。会话仅用 `getRandomValues` 签发草稿附件 id。Node 半侧 HTTP 断言受信任权威对 `settings.describe`／`credentials.describe`／`llm.discoverModels` 得到 404（栅栏已通过），对 `settings.openDocument` 以及原生／preset 创作方法得到 403。settings 插件在 `isLoopback` 为 false 时仍读取 Host settings。
