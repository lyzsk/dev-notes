# codex

## Shadowsocks PAC 模式下 ChatGPT 一直 Reconnecting / request timed out

不用改 `HTTP_PROXY / HTTPS_PROXY` 环境变量，不用换 provider，也不会把历史对话拆开

1. 修改 `~/.codex/config.toml`

找到现有 `[features]`，保留原配置，只增加两个字段：

```toml
[features]
memories = true
network_proxy = true
respect_system_proxy = true
```

2. 重启 ChatGPT.exe

改完配置要重启桌面应用才读取。先确认没有正在生成的回复，再正常关闭：

```powershell
Get-Process ChatGPT -ErrorAction SilentlyContinue | ForEach-Object {
    $_.CloseMainWindow() | Out-Null
}
codex app
```

不要在还有回复生成时强杀。若只是 `Reconnecting… waiting for network`，没有正在写的回复，才按实际窗口状态处理。

3. 验证

```powershell
codex doctor --network-only --summary
codex features list | findstr /i "proxy"
```

本次重启后实测：

```text
Configuration: ✓ config loaded
Connectivity:  ✓ network
               ✓ websocket connected (HTTP 101 Switching Protocols)
               ✓ reachability active provider endpoints are reachable over HTTP
4 ok · 0 warn · 0 fail

network_proxy          experimental   true
respect_system_proxy   experimental   true
system_proxy_fallback  stable         true
```

桌面端也不再显示 `Reconnecting`，已恢复正常 `ChatGPT said / Thinking` 状态。
