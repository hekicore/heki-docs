# Shadowsocks UoT v1/v2

Heki 的 SS AEAD / SS2022 入口支持 UDP over TCP（UoT）v1/v2，包括 v2 固定目标和多目标模式。不需要增加服务端开关，客户端必须自行支持并启用 UoT。

UoT 将 UDP 数据报封装到 Shadowsocks TCP 连接中。它与 VMess/VLESS 使用的 XUDP 是不同的封装，不能混用，也不会改变 SS/SS2022 的加密、nonce、chunk 或普通 UDP session 格式。

## 使用条件

- 节点使用 Heki 支持的 SS AEAD 或 SS2022 cipher，客户端与服务端配置一致。
- 客户端支持所选 UoT 版本，并在 Shadowsocks 出站中启用 `udp_over_tcp`。
- 客户端需要代理 UDP 目标；仅启用 TCP 转发不会自动获得 UoT 能力。
- ShadowTLS 本身不承载原生 UDP，使用 ShadowTLS 插件时如需 UDP，也应在内层 Shadowsocks 出站启用 UoT。

Heki 支持 v1/v2，但具体使用哪个版本以及固定目标或多目标模式取决于客户端实现和配置，请参考对应客户端文档。

## sing-box 示例

以下是 Shadowsocks 出站的关键配置。将地址、端口、加密方法和密码替换为实际节点值：

```json
{
  "type": "shadowsocks",
  "tag": "ss-uot",
  "server": "node.example.com",
  "server_port": 443,
  "method": "2022-blake3-aes-256-gcm",
  "password": "your-ss-password",
  "udp_over_tcp": true
}
```

使用 ShadowTLS 时，`udp_over_tcp` 仍配置在内层 `shadowsocks` 出站，而不是 `shadowtls` 出站。完整的 ShadowTLS + sing-box 配对示例见 [XBoard Shadowsocks 客户端配置](ss/xboard-ss.md#客户端配置示例)。

## 服务端行为

- 实际 UDP 目标继续执行节点目标限制、审计与出口规则、UDP 路由、限速和流量统计。
- 每条 UoT 连接最多同时保留 256 个目标，空闲目标按 `udp_timeout` 回收。
- SS 和 SS2022 原生 UDP 也可[复用出口端口](other/udp-full-cone.md)。使用原生 UDP 时，无需启用 UoT。
- UoT 只是传输封装，不会绕过 BT 过滤、黑白名单、出口封禁或用户限制。

## 多目标模式与 UDP Full Cone

如果应用需要在同一个 UDP 端口与多个对端通信，请让客户端在同一条 UoT 流内使用 v1 或 v2 多目标模式。上面的 `udp_over_tcp` 开关只启用封装，客户端还决定是否复用会话。

| 客户端模式 | Heki 的处理 |
| --- | --- |
| UoT v1 或 v2 多目标 | 同一流、同一地址族、同一直连绑定地址共用一个 UDP 出口端口，回复中带上实际发送方的 IP 和端口 |
| UoT v2 固定目标（`isConnect=true`） | 只与请求指定的对端通信。回复帧没有来源字段，其他对端的报文不会作为该目标的回复交给客户端 |

例如，客户端在同一条流上依次发往 A、B、A，两个 IPv4 目标都走同一个直连出口。若 A 看到的源端口是 42000，B 也会看到 42000。在映射有效期间，第三个对端 C 发往该地址和端口的报文到达 Heki 后，客户端看到的来源是 C。

新建流、切换绑定地址、切换 IPv4 / IPv6 或映射超时后，端口可能改变。经代理转发的出口由对应上游决定映射方式。公网 NAT、安全组和防火墙仍可能改写端口或拦截第三方回包。排查时请同时确认客户端没有按目标拆分流、服务端出口选择一致，以及外层网络允许回包。

## 无法使用时排查

1. 确认客户端确实支持 Shadowsocks UoT，而不是只支持 VMess/VLESS XUDP。
2. 确认 `udp_over_tcp` 写在 Shadowsocks 出站上；使用 ShadowTLS 时不要误写到插件出站。
3. 核对两端 cipher、密码、端口及插件配置是否一致。
4. 检查客户端请求是否包含 UDP 目标，以及服务端路由、审计和出口规则是否允许该目标。
5. 若连接建立后空闲目标被回收，检查 `udp_timeout` 和客户端保活行为；不要通过调大超时绕过目标限制或审计规则。
