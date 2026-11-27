# doufu-surge-loopback

Surge 模块：把发往 `10.7.0.1` 的数据包收进 Surge VIF，交换源、目的 IP 后交回本机协议栈，替代 LocalDevVPN，给本机开发工具（如 SideStore）提供回环。需要 **Surge iOS 5.23.0+ / Surge Mac 6.10.0+**，并开启增强模式（Enhanced Mode），否则 `[IP Rewrite]` 不生效。

## 安装

在 Surge 里添加模块，填下面这个地址：

```text
https://raw.githubusercontent.com/James-bot2/doufu-surge-loopback/main/LocalDeviceLoopback.sgmodule
```

启用模块后，把开发工具的目标地址设为 `10.7.0.1` 即可。本机服务仍需实际监听；模块不会创建服务，也不会把目标地址映射为 `127.0.0.1`。

## 模块内容

- `[General] ipv6-vif = disabled`：关闭整个 VIF 的 IPv6（SideStore 这类工具只认没有 IPv6 地址的 utun 接口）
- `[General] tun-included-routes = %INSERT% 10.7.0.1/32`：把 `10.7.0.1/32` 收进 VIF
- `[IP Rewrite] 10.7.0.1 = reflect`：包层回环

如需改目标 IP，同时改 `tun-included-routes` 的 `/32` 路由和 `[IP Rewrite]` 的地址。

## 来源

对应 Loon 插件 `LocalDeviceLoopback.lpx`（`include-tun` + `[IP Rewrite] reflect` + `ipv6-vif=off`）的 Surge 版。Quantumult X 没有 reflect 功能，做不了等价物。
