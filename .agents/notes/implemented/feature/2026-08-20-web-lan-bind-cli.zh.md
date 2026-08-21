# Agent Note: Ship LAN `dsh web --host 0.0.0.0` without authentication

Status: implemented

[English](2026-08-20-web-lan-bind-cli.md) | 中文

## Problem

操作者需要从同一网络中的其他设备打开 Web UI。HTTP 承载层、局域网 URL 行和 `/api` 信任栅栏已经实现全接口绑定，但未经认证的 agent（智能体）可以运行 bash，因此暴露该套接字是受信任网络上的选择，而不是默认行为。

## Decision

`dsh web --host 0.0.0.0` 是显式的局域网接入选项。默认绑定仍是 `127.0.0.1`。CLI（命令行界面）只接受这两个 `--host` 取值，并在 webserver 行激活前拒绝任何其他地址。Web 运行时把非回环 IPv4 字面量推导进 `/api` 信任栅栏，并在就绪行打印其中第一个。本机浏览器交接仍打开回环 URL。没有认证层。特权 RPC（原生对话框、配置面、agent preset 创作）仍只限回环，归属[浏览器信任栅栏](../architecture/2026-07-28-api-browser-trust-boundary.md)。两种监听模式仍是[绑定地址约定](2026-07-22-web-bind-address.md)。

## Alternatives considered

**等到有认证层再开放 `--host 0.0.0.0`。** 不予采纳，因为局域网使用是当前操作者路径，信任栅栏已经点名推导出的 LAN IP 字面量，而认证仍是 connection README 上的延期工作。

**把 `--host <lan-ip>` 作为第三种监听模式。** 不予采纳，因为 CLI 的网络约定保持 webserver schema 已经承认的两个取值：回环与全接口。

**增加 `--lan` 布尔 flag。** 不予采纳，因为 `--host 0.0.0.0` 直接说明最终的套接字，无需第二套术语。

## Consequences

受信任网络上的操作者运行 `dsh web --host 0.0.0.0`，并打开打印出的局域网 URL。不可信网络不得使用该绑定。

## Testing

web-startup 的 Loader 组合会发布 `--host 0.0.0.0`，并在消费者激活前拒绝任何其他 host。构建后的 CLI help 会给出全接口示例，并把 `--host 192.168.1.5` 当作不会启动服务器的用法错误。组装后的 `dsh web` 快照会启动 `--host 0.0.0.0 --no-open`，打印回环 URL，并在机器有非回环 IPv4 地址时额外打印局域网 URL。
