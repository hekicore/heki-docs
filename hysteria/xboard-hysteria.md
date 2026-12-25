# XBoard 对接 Hysteria2

[Gecko 和端口跳跃配置示例](heki/config-examples.md#hy2-hopping) · [自签证书与旧版订阅核对](other/upgrade-rollback.md#subscription-pin)

同一 Hysteria2 UDP 会话可以切换目标。相同直连绑定地址和 IP 地址族的目标复用出口端口。客户端示例和网络条件见 [UDP 端口复用与 Full Cone](other/udp-full-cone.md)。

## 第一步，在面板添加一个节点


## 第二步，配置 Heki

!> hysteria 必须配置证书。

```ini
type=xboard
server_type=hysteria
panel_url=https://your-xboard.com
panel_key=your-api-key
node_id=1
```

### XBoard 证书与运行时补充

- 面板若下发 `server_name`、`up_mbps`、`down_mbps` 等 Hysteria2 参数，heki 会按面板值接入运行配置
- 面板明确下发 `obfs=none` 时，heki 会关闭 Salamander 混淆，不会继承本地旧的 `hysteria_obfs_type`
- 面板只有在下发 `obfs=salamander` 且同时有 `obfs-password` / `obfs_password` 时，heki 才会启用 Salamander
- XiaoV2Board 下发 `obfs=gecko` 时，Heki 使用官方 Gecko UDP 形状混淆；密码必填，缺密码或未知类型会阻止启动，不会退回明文。Surge 的 `gecko-password` 与节点用户认证密码不是同一字段
- Xiao 的客户端 `port` 与服务端 `server_port` 会分别处理；客户端端口/范围可作为端口跳跃输入，服务端仍只监听真实 UDP 端口
- 面板若下发 `cert_config`，且本地证书项为空，heki 会自动补全证书模式和证书来源
- 若面板下发的是 `cert_mode=content`，heki 会把 PEM 证书内容安装到本地托管目录，并复用现有 TLS 热加载路径；兼容 `public_key/private_key`、`cert_content/key_content`、`cert/key` 等常见字段别名
- 证书优先级为 `本地手动证书 > 面板下发证书内容 > 自动申请证书`；如果你已经显式填写 `cert_file/key_file` 或 `hysteria_cert_file/key_file`，面板 cert push 不会覆盖它们
- 面板下发包含私钥的 `ech_server_keys` / `ech_key` 时，Hysteria2 会启用 ECH；仅有 `ech_enable` 或客户端 `ech_config` 不足以启用服务端 ECH。本地显式配置优先，通用密钥生成、配置优先级和客户端配对见 [Hysteria2 ECH 配置](hysteria/ech.md)。

参考: [heki 详细配置项](heki/heki-config.md)

## 第三步，启动 Heki

```
heki start
```

若出现启动失败的情况，使用`heki log`查看错误信息
