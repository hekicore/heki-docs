# XUDP 与 WebSocket 传输

## XUDP 支持

Heki 的 VMess、VLESS 支持 XUDP，无需增加服务端开关。XUDP 将 UDP 数据报封装到代理连接中；需要客户端支持并选择 XUDP，同时开启 UDP 转发。它与 Shadowsocks 的 UoT 是不同的封装，不能混用。

支持范围以所用传输和客户端为准：VMess/VLESS 的 TCP、WS、WS+TLS 可承载 XUDP；VLESS Reality + TCP + Vision 也已有 XUDP 支持。WS 不能与 `xtls-rprx-vision` flow 组合，WS 节点的 flow 应为空或 `none`。不承诺 Xray XUDP GlobalID 的跨外层连接会话迁移。

Mihomo 示例（将地址、UUID、路径和 TLS 域名替换为实际节点配置）：

```yaml
proxies:
  - name: Heki-VLESS-WS
    type: vless
    server: node.example.com
    port: 443
    uuid: 11111111-1111-1111-1111-111111111111
    network: ws
    tls: true
    servername: node.example.com
    udp: true
    packet-encoding: xudp
    ws-opts:
      path: /vless
      headers:
        Host: node.example.com
```

VMess 使用对应节点的 `type: vmess`、`cipher: auto`（AEAD 订阅建议省略 `alterId`），其余 WS/TLS 参数按节点填写，保留 `udp: true` 与 `packet-encoding: xudp`。客户端订阅没有输出这些选项时，需要在客户端覆盖或调整订阅模板；仅修改 Heki 不会改写客户端订阅。

### UDP 端口复用与返回来源

同一个 XUDP 子流可以发送到多个目标。使用相同直连绑定地址、相同 IP 地址族时，Heki 复用 UDP 出口端口，并在回包中写入实际来源 IP 和端口。示例中的 `packet-encoding: xudp` 用于选择封装，能否复用同一子流取决于客户端。

例如，同一子流先访问两个 IPv4 服务器，随后第三个服务器向同一出口端口发包。只要映射仍有效且报文能到达 Heki，客户端就能收到标明第三个服务器地址的回复。不同子流、不同绑定地址、不同地址族分别处理。每个子流最多保留 256 个目标，空闲时间由 `udp_timeout` 控制。

普通 VMess / VLESS 固定目标 UDP 连接只与原目标通信。非直连出口继续使用所选路由，外层 NAT 和防火墙也会影响公网测试结果。

### Xray 客户端的 VLESS 配置 :id=xray-vless-settings

如果 Xray 启动时报 `settings.vnext` 已移除，先检查客户端版本。Xray v26.12.22 要求直接在 `settings` 中填写 VLESS 出站参数。把原来 `vnext[0]` 下的地址、端口和 `users[0]` 下的用户参数移到同一层。多个目标或用户需要分别配置出站。

下面是 VLESS、Reality 和 Vision 搭配使用的出站示例。把地址、端口、UUID、SNI、公钥和 short ID 换成节点提供的值。这里使用 TCP，不能将同一份 Vision 配置直接改成 WS。

```json
{
  "protocol": "vless",
  "settings": {
    "address": "node.example.com",
    "port": 443,
    "id": "11111111-1111-4111-8111-111111111111",
    "encryption": "none",
    "flow": "xtls-rprx-vision"
  },
  "streamSettings": {
    "network": "tcp",
    "security": "reality",
    "realitySettings": {
      "serverName": "www.example.com",
      "fingerprint": "chrome",
      "publicKey": "替换为节点的 Reality 公钥",
      "shortId": "0123456789abcdef"
    }
  }
}
```

若客户端由面板订阅生成配置，请同时检查订阅模板。旧客户端仍在使用旧格式时，按客户端版本分别提供模板。先用 `xray run -test -c config.json` 检查完整客户端文件，再分别验证 TCP 连接和 UDP 回包。

### WebSocket early data

VMess/VLESS 的普通 WebSocket（含 WS+TLS）入口支持客户端通过 `Sec-WebSocket-Protocol` 携带 Base64 early data。前置数据会在后续 WebSocket 帧之前交给对应协议处理，服务端自动接收，不需要增加配置开关。此入口的单个合法 Base64 token 按 early data 处理。

Mihomo 可在前述 WS 节点的 `ws-opts` 中增加：

```yaml
ws-opts:
  path: /vless
  headers:
    Host: node.example.com
  max-early-data: 2048
  early-data-header-name: Sec-WebSocket-Protocol
```

- 客户端自动编码首段协议数据，不要手动向 `headers` 写入固定的 `Sec-WebSocket-Protocol` 内容。
- 反向代理/CDN 需要支持 WebSocket，并原样转发该请求头。
- `max-early-data: 0` 可关闭客户端 early data，继续使用普通 WebSocket。
- WebSocket early data 不是 TLS 0-RTT；WS 也不能与 `xtls-rprx-vision` flow 组合。
- 完整面板和客户端示例见 [VMess early data](v2ray/xboard-v2ray.md#websocket-early-data-示例) 与 [VLESS early data](vless/xboard-vless.md#websocket-early-data-示例)。

## WS 主动心跳

Heki 支持回复客户端 Ping，也可主动定时发送标准 WebSocket Ping，适用于经 Nginx、CDN 等代理后，因传输连接空闲而被提前关闭的 VMess/VLESS/Trojan WS 连接。

主配置 `heki.conf`：

```ini
# 单位秒，默认 0 关闭，范围 0..86400；按需开启
ws_heartbeat=30
```

仅对一个节点开启时，在其 `nodes/node_<ID>.conf` 已有 `[USER]` 标记下添加：

```ini
ws_heartbeat=30
```

其他节点继承主配置；节点写 `ws_heartbeat=0` 可单独关闭，删除该行恢复继承。修改后重启所属实例。`heki config --effective` 可查看启动时的值及来源。

Docker Compose 使用小写环境变量，按现有配置结构添加：

```yaml
services:
  heki:
    environment:
      ws_heartbeat: "30"
```

修改环境变量后执行 `docker compose up -d` 重新创建容器。优先级：节点 `[USER]` > 小写环境变量 > 主配置文件 > 默认 `0`。

注意：

- 间隔应小于前置代理的空闲超时，例如代理为 60 秒时可设为 30 秒。前置代理需要支持 WebSocket 并允许控制帧通行。
- 仅用于 VMess/VLESS/Trojan 的 WS（含 WS+TLS），不影响 TCP、HTTPUpgrade、XHTTP、gRPC 或其他协议。客户端应正常处理标准 Ping/Pong，无需新增专用握手。
- 控制帧不计入用户代理流量，也不会延长 `tcp_timeout` 或 XUDP 的 `udp_timeout`；这些业务空闲超时依然有效。持续数据写入时会跳过当次心跳，避免排队。
- 心跳不能防止网络切换、代理硬性连接寿命限制、客户端休眠或主动断线。若仍断线，应记录客户端版本、断线间隔及中间代理，再结合日志定位。
