# Windows Codex 重连与 10061：先对齐本机代理端口

**先别换节点、重装或重置网络。** 如果同一台电脑的网页版能回消息，但 Windows 桌面端的新对话也反复出现 `Reconnecting… waiting for network` 或 `os error 10061`，先排查桌面端有没有沿用旧的本机代理地址。

## 这次怎么定位的

| 对照 | 实测结果 | 能说明什么 |
| --- | --- | --- |
| 同机网页版发短消息 | 正常回复 | 网页会话可用，不能代表桌面端走同一条链路 |
| 连接正在使用的本机代理端口 `10811` | `True` | 本机端口有服务监听 |
| 通过 `10811` 请求 ChatGPT 首页 | `CONNECT=200 HTTP=200` | 该代理能抵达网页入口，不证明 Codex 已登录的消息流可用 |
| 查用户级代理变量和当前 PowerShell 环境 | `HTTP_PROXY`、`HTTPS_PROXY`、`ALL_PROXY` 仍指向 `10810` | 找到两处配置不一致 |
| 测旧端口 `10810` | `False` | 旧端口不可用，和 10061 现象吻合 |
| 只纠正这三个变量，再彻底退出、重新打开桌面端 | 桌面端恢复 | 没换节点，也没靠重装解决 |

10061 的意思是目标连接被拒绝，通常应先查连接地址有没有服务监听。它本身不能指出是哪个地址出了问题，也不是账号停用通知。[微软错误码说明](https://learn.microsoft.com/en-us/windows/win32/winsock/windows-sockets-error-codes-2)

## 下次按这个顺序走

1. **做网页对照。** 在同一电脑、同一账号下开新网页会话，试一句短消息。先不改代理节点、TUN、防火墙或证书设置。
2. **测正在使用的端口。** 从代理应用底栏看实际的 HTTP 或 mixed 本地端口。下面的 `10811` 是本次的值，别照搬到别的电脑。
3. **只读查旧地址。** 看 Windows 用户级变量和当前 PowerShell 环境；若发现另一个本机端口，再测那一个。PowerShell 里的变量不是桌面进程的直接证据，值对不上只是排查线索。
4. **确认旧端口确实不可用，才改值。** 只改那三个已确认错误的代理变量。保存项目、完全退出桌面端再打开，先测一个新对话；短消息能回后，再试一次实际任务。别在任务写文件时强制结束进程。

### PowerShell：只读诊断

```powershell
Test-NetConnection 127.0.0.1 -Port 10811 -InformationLevel Quiet
curl.exe -sS -o NUL -w 'CONNECT=%{http_connect} HTTP=%{http_code}\n' --max-time 10 --proxy http://127.0.0.1:10811 https://chatgpt.com/

foreach ($scope in 'Process','User','Machine') {
  foreach ($name in 'HTTP_PROXY','HTTPS_PROXY','ALL_PROXY') {
    $value = [Environment]::GetEnvironmentVariable($name,$scope)
    if ($value -match '(?:localhost|127\.0\.0\.1|\[::1\]):(\d+)') {
      "$scope $name port=$($Matches[1])"
    }
  }
}

# 仅把这里的 10810 替换为上面检出的可疑旧端口
Test-NetConnection 127.0.0.1 -Port 10810 -InformationLevel Quiet
```

### PowerShell：确认后修复本次的端口错配

以下命令是 **10810 → 10811** 的案例。先记下自己的原设置，确认新端口的代理协议与原设置兼容。脚本仅替换指定本机地址的旧端口，保留协议及其他设置；不写系统级变量。用户级代理变量会影响其他采用它们的应用，不要在仅为别的软件保留旧代理时照搬。

```powershell
foreach ($scope in 'User','Process') {
  foreach ($name in 'HTTP_PROXY','HTTPS_PROXY','ALL_PROXY') {
    $value = [Environment]::GetEnvironmentVariable($name,$scope)
    if ($value -match '(?:localhost|127\.0\.0\.1|\[::1\]):10810\b') {
      $newValue = $value -replace '(?:localhost|127\.0\.0\.1|\[::1\]):10810\b','127.0.0.1:10811'
      [Environment]::SetEnvironmentVariable($name,$newValue,$scope)
      "$scope $name -> 10811"
    }
  }
}
```

**如果端口已经一致，或修正后仍断线，不要继续套这个修复。** 检查桌面端实际报错的目标地址、Codex 配置中残留的代理或自定义服务地址，或者桌面端的长连接。正常的首页请求不能替代登录后的消息流测试。[OpenAI 网络排查指南](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps) · [相似的 Windows 10061 记录](https://github.com/openai/codex/issues/47264)

分享输出时只贴错误码、端口和测试结果，不公开代理凭据、订阅地址或完整日志。
