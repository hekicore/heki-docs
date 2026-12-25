# ppanel 对接 Hysteria2

[Gecko 和端口跳跃配置示例](heki/config-examples.md#hy2-hopping) · [自签证书与旧版订阅核对](other/upgrade-rollback.md#subscription-pin)

## 第一步，在面板添加一个节点

在 ppanel 后台添加 Hysteria2 节点，配置端口、SNI、带宽限制等参数。

使用 `cert_mode=self` 时，Heki 会通过状态上报的 `X-Node-Certificate-SHA256` 请求头发送实际叶证书指纹，PPanel 保存为 `cert_pin_sha256`。更换证书后下次心跳会更新指纹，客户端需刷新订阅。

旧版 PPanel 可能接受心跳却没有保存叶证书指纹。先检查服务端对应协议的 `cert_pin_sha256` 是否与当前证书一致，再检查实际下载的订阅。若后端没有这个字段，单独修改模板无法补齐指纹。可使用与域名匹配的可信证书，或先升级面板后端并迁移订阅模板。

旧版默认 Clash 模板可能只接受 `hysteria2`，而节点类型是 `hysteria`，这样会过滤掉整个节点。使用[旧版兼容补丁](other/upgrade-rollback.md#subscription-pin)时，原版模板会自动适配。自定义模板需同时检查协议允许列表和输出分支，使它们都接受这两种名称。

**PPanel v2.2.0 的默认 Clash 模板也要检查。** 本地全新安装时，面板能保存自签指纹，默认模板生成的 Hysteria2 节点却缺少 `fingerprint`。Mihomo 会报 `certificate signed by unknown authority`。使用可信 CA 签发的证书时，不需要为此添加自签指纹。

如果当前 Clash 订阅模板没有输出这个指纹，自签证书节点将无法直接使用。备份现有 Clash 模板后，在其 Hysteria2 分支的 `type: hysteria2` 下一行增加：

```gotemplate
  {{- if ne (default "" $proxy.CertPinSHA256) "" }}
  fingerprint: {{ $proxy.CertPinSHA256 | quote }}
  {{- end }}
```

通过面板管理界面保存模板，确保指纹字段与 `server`、`port` 同级。示例变量名是 `$proxy`，自定义模板请沿用原有循环变量。重新下载订阅后，如果字段仍然缺失，检查当前 User-Agent 是否命中刚修改的模板，并按面板提供的方式刷新模板缓存。仅重启 Heki 不会更新面板缓存。

验证时先核对 [证书与订阅指纹](other/upgrade-rollback.md#subscription-pin)，再用 Mihomo 选择该节点实际访问一个测试目标。证书续签后重复这两步，确认没有继续下发旧值。

这里使用的是叶证书 SHA-256，不是 `client-fingerprint`（浏览器 TLS 指纹），也不是公钥 SPKI hash。正确配置后无需设置 `skip-cert-verify: true`。其他订阅格式需按各客户端字段单独适配，不能直接照搬此 YAML 字段；也可改用域名匹配的可信证书。

可选配置项：
- `obfs` / `obfs_password`：混淆类型及密码；支持 `salamander`、`gecko` 和 `none`
- `hop_ports`：生成 UDP NAT 端口跳跃计划；Heki 不为每个跳跃端口启动服务
- `hop_interval`：客户端跳跃间隔（秒），不改变静态 NAT 规则；未填写时计划显示 30 秒
- `up_mbps` / `down_mbps`：带宽限制

混淆兼容说明：

- ppanel 明确下发 `obfs=salamander` 且同时有 `obfs_password` 时，heki 会启用 Hysteria2 Salamander。
- ppanel 明确下发 `obfs=gecko` 时启用 Gecko UDP 形状混淆；Gecko 缺少 `obfs_password` 会拒绝启动，不会退回明文。Surge 实机互操作仍需单独验证。
- ppanel 明确下发 `obfs=none` 时，heki 会关闭混淆，不会继承本地旧的 `hysteria_obfs_type`。
- 兼容旧 ppanel 字段：如果面板没有 `obfs` 字段但下发了 `obfs_password`，heki 仍会按旧语义启用 `salamander`。
- 未知混淆类型会明确报错，不会静默改成 `none` 或 Salamander。

在 Heki 主配置中，`hop_firewall_auto=false` 仅输出转发计划。设置为 `true` 后，Heki 可在 Linux 上自动维护专属 nftables 规则，需要 root 或 `CAP_NET_ADMIN`。规则应用、换代和清理会校验 Heki 所有权及配置冲突；其他平台只生成计划。Docker Desktop 还需另行发布对应 UDP 端口范围。

> Hysteria2 基于 QUIC/UDP 协议，中转服务器需要支持 UDP 转发

## 第二步，配置 Heki

!> hysteria 必须配置证书。

```ini
type=ppanel
server_type=hysteria
panel_url=https://your-ppanel.com
panel_key=your-secret-key
node_id=1

# 证书配置（三选一）
# 方式一：自动申请（推荐，heki 会自动从面板获取域名申请证书）
cert_domain=your-domain.com
cert_mode=http

# 方式二：手动指定证书
# hysteria_cert_file=/path/to/fullchain.pem
# hysteria_key_file=/path/to/private.key

# 方式三：自签证书（须确认订阅模板输出 pin，见上文）
# cert_mode=self
```

参考: [heki 详细配置项](heki/heki-config.md)

## 第三步，启动 Heki

```bash
heki start
```

若出现启动失败的情况，使用 `heki log` 查看错误信息
