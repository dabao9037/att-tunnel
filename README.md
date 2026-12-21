# att-tunnel

AT&T 家宽/商宽线路丢包根治：Xray VLESS Reverse 反向隧道一键部署。

**不绑域名**，B 端直连 A 的公网 IP；**B 换 IP 全自动重连**，无需改任何配置。

## 为什么有用

AT&T 的 BGW 网关固件里写死了一个上限：**每秒约 50 个新建入站连接**（突发 100），超出直接随机丢弃。这份预算是整条线路上所有 VM 共享的。

传统链式中转是「中转机主动连住宅机」，用户的并发全都变成打向住宅机的**入站**新连接，瞬间打爆预算 —— 表现就是 ping 通、老连接不断，但新连接随机失败。

反向隧道把方向反过来：

```
用户 ──> A（境外入口, 443）  <══ 反向隧道 ══  B（AT&T 出口） ──> Internet
                                B 主动外拨，零入站
```

- 用户的所有并发落在 **A**（境外线路，没这个限制）
- **B → A 只有一条连接**，且是 B 主动外拨的出站连接，长期保持
- B 代表用户出网，也是出站方向

B 侧的入站新连接数≈0，那份被打爆的预算不再被消耗。这不是调参，是把最吃预算的流量整个搬离受限线路。

顺带两个好处：B 换 IP 不用改配置；B 对外零暴露（不监听任何端口）。

## 用法

需要两台机器。**先 A 后 B。**

### 1. 服务器 A（境外稳定公网入口）

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/dabao9037/att-tunnel/main/install.sh)
```

选菜单 `1`。跑完会打印一行给 B 用的命令，直接复制。

要求：443 未被占用、公网 IP 固定（不绑域名的代价就是 A 的 IP 不能变）。

**端口自动降级：`443` → `8443` → 随机高位端口。** 443 空闲就用 443；被占就用 8443；8443 也被占就选一个随机高位端口。全程**不会动你已有的服务**。想自己指定：

```bash
ATT_PORT=8443 bash <(curl -fsSL https://raw.githubusercontent.com/dabao9037/att-tunnel/main/install.sh) --server-a
```

注意：非 443 的 REALITY 伪装效果会打折（Xray 自己也会告警）。能腾出 443 就腾。

## 只生成一条链接（Vision）

每个节点只生成一条分享链接，**必带 `flow=xtls-rprx-vision`**，一切以抗封为准。

客户端导入后请核对 `flow` 字段在不在。`flow` 必须**两端完全一致**，客户端丢了这个参数就会报 `EOF` / `502`，服务端日志会写：

```
account ... is rejected since the client flow is empty
```

## 抗封说明

默认配置是 **VLESS + REALITY + XTLS Vision over TCP**，这是 REALITY 设计时的主用场景，也是目前社区最主流的抗封组合：

- **REALITY**：没有自签证书、不需域名。对外展示的是真实站点（默认 `www.debian.org`）的**真证书**；被主动探测时流量直接回落到该真站，探测者看不出异常。
  实测：从外部 `openssl s_client` 直连 A:443，得到 `subject=CN = www.debian.org`、`issuer=Let's Encrypt (YR1)`、`Verify return code: 0 (ok)`。
- **XTLS Vision**（`flow=xtls-rprx-vision`）：消除 TLS-in-TLS 指纹。没有它的话，TCP+REALITY 的内层 TLS 握手会在外层 TLS 里形成可识别特征。这是抗封的关键项。
- **端口建议用 443**。非 443 的 TLS 流量本身就显眼，Xray 自己也会对此告警。

关于传输方式：有人认为 XHTTP 伪装更好（看起来像 HTTP/2 访问），但它**不能与 Vision 共用**，而且 Clash/Mihomo 系客户端支持不完整。权衷之下默认选 **RAW + Vision**：兼容所有客户端，且指纹特征更小。

剩下的风险不在协议层：**回落域名要选你所在网络真实访问得通、且流量量级合理的站**（默认那批均已实测 REALITY 握手可用）；以及不要把节点做成公开代理。

**传输方式默认 RAW（`type=tcp`）**，所有客户端都支持。

> 之前默认 XHTTP，客户端不支持或未正确配置时会报
> `unexpected response version. Expecting 0 but actually 72`
> （72 = 字符 `H`，即 VLESS 层收到明文 HTTP）。
> 常见于 Clash / Mihomo 系客户端（它们用 `cp.cloudflare.com` 做健康检查，所以错误里常带这个地址）。

想用 XHTTP（伪装更好，但客户端必须支持）：

```bash
ATT_TRANSPORT=xhttp bash <(curl -fsSL https://raw.githubusercontent.com/dabao9037/att-tunnel/main/install.sh) --server-a
```

**Xray 版本强制 v26.6.27**（26.7 及以后的版本有 bug）。本工具只用自己那份 `/usr/local/bin/xray`，**不复用机器上其他版本**；发现版本不对会自动卸载重装。

> A/B 两端 Xray 版本必须一致。不一致时客户端会报
> `unknown version: 72`（72 = 字符 `H`，即收到明文 HTTP 而不是 VLESS）。

需要换版本（两端都要改）：

```bash
ATT_XRAY_VER=v26.6.22 bash <(curl -fsSL https://raw.githubusercontent.com/dabao9037/att-tunnel/main/install.sh) --server-a
```

**与现有节点完全隔离。** 本工具用独立配置 `/usr/local/etc/att-tunnel/config.json` 和独立服务 `att-tunnel.service`，**不覆盖 `/usr/local/etc/xray/config.json`，也不重启你的 `xray.service`**。机器上已有 3x-ui / NodeLite / 手动节点都能并存。卸载也只动自己的东西。

**已装过 Xray？** 脚本会直接复用（不重装），并自动探测版本是否支持 Reverse + XHTTP；不支持才询问你是否升级。除 `/usr/local/bin/xray` 外，也会自动在 `/usr/bin`、3x-ui、宝塔等常见路径查找。

**伪装域名（SNI）** 默认用 `www.debian.org`，与 NodeLite 保持一致。预置列表也和 NodeLite 同步，部署时会自动挑选当下真实可用的一个。想指定其他域名：

```bash
ATT_SNI=www.gog.com bash <(curl -fsSL https://raw.githubusercontent.com/dabao9037/att-tunnel/main/install.sh) --server-a
```

（指定的域名不支持 TLS 1.3 时会告警并自动回退到预置列表）

## DNS：屏蔽 SVCB(64) / HTTPS(65) 记录（默认开启）

安装时会在本机起一个独立的 dnsmasq 实例（机器上已有 dnsmasq 在跑时则只注入配置、不另起实例），只做一件事：**丢弃 SVCB(Type 64) 与 HTTPS(Type 65) 两类 DNS 记录**。

为什么：

- 这两类 RR 的应答里带 `ipv4hint` / `ipv6hint`（**真实地址**）和 `ech`（加密 SNI 配置）。
- 在 Fake-IP 代理体系下，客户端拿到 hint 会直接按真实 IP 连，绕过假 IP 与域名分流；`alpn=h3` 又会把流量推进 QUIC(UDP/443)，于是出口 IP 和 DNS 一起漏。
- 过滤后客户端按 RFC 9460/9461 自动回退 A/AAAA + h2，业务功能不受影响，代价只是失去 HTTP/3 与 ECH。

行为与保护：

- 依赖 dnsmasq >= 2.86（`filter-rr` 自 2.86 起提供）。版本不够时**跳过**并告警，不会把系统 DNS 改坏。
- 会把 `/etc/resolv.conf` 备份后指向 `127.0.0.1`，同时让出 53 端口：systemd-resolved 写 `DNSStubListener=no`，NetworkManager 写 `dns=none`。
- 任何一步失败立即回滚、恢复原 resolv.conf。
- 上游 DNS 沿用系统原有配置（自动剔除环回地址，不会自环）。
- 只过滤 DNS，不封 UDP/443；浏览器已缓存的 Alt-Svc 仍可能继续走 QUIC，需要时在 `chrome://net-internals/#sockets` 里 Flush sockets。

开关：

```bash
SVCB_BLOCK=0 bash install.sh install   # 本次安装不做屏蔽（默认 1 = 做）
bash install.sh --dns-block     # 只开屏蔽
bash install.sh --dns-status    # 看状态并实测
bash install.sh --dns-unblock   # 关闭并还原
```

验证：

```bash
dig +short A     example.com @127.0.0.1   # 有答案
dig +short HTTPS example.com @127.0.0.1   # 空 = 已过滤
```


### 2. 服务器 B（AT&T 出口机）

把 A 输出的那行原样粘过去执行：

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/dabao9037/att-tunnel/main/install.sh) --bridge <TOKEN>
```

token 里含隧道密钥，只在你自己两台机器间使用，不要外发。

### 3. 导入客户端

A 端菜单 `3` 看分享链接，任意支持 VLESS + REALITY + XHTTP 的客户端导入即可。

## 一个节点 = 一台出口机（严格 1:1）

从 v2.0.0 起，**每个节点绑定自己专属的出口机**，互不共享：

```
用户 ──> A（境外入口, 443）  <══ 隧道 ══  B1（出口机 1）
         node1 ──> portal-node1
         node2 ──> portal-node2  <══ 隧道 ══  B2（出口机 2）
         node3 ──> portal-node3  <══ 隧道 ══  B3（出口机 3）
```

实现上，A 端 `reverse-in` 挂多个 bridge client，每个带自己的 `reverse.tag`，路由一节点一条规则：`user:[nodeX] -> portal-nodeX`。多台 B 复用同一个反代端口，不用额外放行。

**B 端脚本无需任何改动** —— 它只认 token 里的 uuid，一台 B 一个 uuid 天然分开。

### 加一个节点（连带它的出口机）

菜单 `5`。会生成两个 uuid：一个给客户端，一个给这个节点专属的出口机，然后直接打印那台出口机的部署命令：

```bash
bash install.sh --add node2      # 非交互指定名称
```

把打印出来的 `--bridge <TOKEN>` 命令拿到对应的出口机上执行即可。节点名只能用字母/数字/下划线/连字符（它会拼进 portal 标签）。

新加的节点在它的出口机部署完之前不可用，脚本会明确提示。

### 出口方式：VLESS 反向、WireGuard 或 Tsubasa（v2.5.0 起按节点选，v2.6.0 起加 Tsubasa）

加节点时选（菜单 5 会问；非交互用 `ATT_NODE_KIND=reverse|wg|tsubasa`；网页面板「添加节点」里有下拉框）：

- **VLESS 反向**（默认）：落地机经一条 TCP 长连接拨入 A 的反代口，打印 `--bridge <TOKEN>`。
- **WireGuard**：落地机用 WireGuard 主动拨 A 的 UDP 口（默认 PersistentKeepalive 15s），落地机照样零公网入站；A 的 Xray 把该节点流量经 WG 隧道送到落地机上只听隧道 IP 的 VLESS 入站，再从落地机出网。打印 `--wg-bridge <TOKEN>`。每个用户连接各走一条 TCP（跑在 UDP 里），线路丢包时不会一条拖慢全部。
- **Tsubasa**（v2.6.0，实验性）：落地机用 [Tsubasa](https://github.com/AFK-in-RL/tsubasa) 的 `tsubasa-tun` 主动拨 A 的 UDP 口（上游支持 FEC 前向纠错、多路径、重排序、避开固定长度的丢包；**当前配置只启用了 FEC 与重排序，多路径未启用（A 只监听一个 UDP 端口、B 用默认 `paths=1`）**），A 的 Xray 把该节点流量经 Tsubasa 的 TUN 送到落地机上只听隧道 IP 的 VLESS 入站，再从落地机出网。打印 `--tsubasa-bridge <TOKEN>`；加/删 Tsubasa 节点不改动 WG/反向的配置。

WireGuard 细节：A 端第一次加 WG 节点时创建接口 `attwg`（随机 UDP 端口，隧道网段 `10.77.0.0/24`，可用 `ATT_WG_PORT` / `ATT_WG_NET` 指定），状态在 `/etc/att-tunnel/wg.json`，`/etc/wireguard/attwg.conf` 由它生成；每个 WG 节点一个 peer、一个 /32 隧道 IP，严格 1:1。加/删 WG 节点用 `wg syncconf` 热更新，不断其它落地机。**A 的云安全组要放行这个 UDP 端口**（所有 WG 节点共用，面板顶部会显示）。WG 默认 MTU 1420，可用 `ATT_WG_MTU`（1280-1420）覆盖；A 端 `fq` 的 `flow_limit` 默认调到 2048，避免单条 WireGuard UDP 流被内核默认的 100 包上限丢包；落地机 keepalive 可用 `ATT_WG_KEEPALIVE`（5-60 秒）覆盖，命令里的 token 会带上这两个值，旧 token 缺字段时自动用默认值。B 的 Xray 通过 systemd `BindsTo` 绑定 `wg-quick@attwg`，WG 接口重启时 Xray 会跟着重启；A 的 Xray 在有 WG 节点时也会等 `attwg` 启动。需要内核支持 WireGuard（5.6+ 自带；OpenVZ/LXC 一般不行，这种机器请用 VLESS 反向）。分享链接、订阅、出口探测、流量统计、SSH 直装和反向节点完全一样。

Tsubasa 细节：A 端第一次加 Tsubasa 节点时安装 `tsubasa-tun`（钉死在 `ATT_TSB_VER`，默认 `300.07`，校验 sha256）并创建 TUN 接口 `att-tun`（随机 UDP 端口，隧道网段默认 `10.99.0.0/24`，可用 `ATT_TSB_PORT` / `ATT_TSB_NET` / `ATT_TSB_TUN_MTU`（1280-1420，默认 1380）指定），状态在 `/etc/att-tunnel/tsubasa.json`，server 配置和每节点口令/IP 的 peers 文件由它生成；B 端 `--tsubasa-bridge <TOKEN>` 安装同一版本并写 `/etc/att-tunnel/tsubasa-client.toml`，Xray 只听在隧道 IP 上。tsubasa 的 `multi` server 是「客户端先发包才学会某个隧道 IP 属于哪个会话」，而 att-tunnel 的流量是 A 发起去 B，所以 B 上有一个常驻小服务 `att-tsubasa-ping.service`（绑定本机隧道 IP 作源地址，每 4 秒向 A 的隧道地址发一个 UDP/9 小包）把 B 的隧道 IP 注册到 server；会话重连后最多 4 秒恢复。**A 的云安全组要放行这个 UDP 端口**（所有 Tsubasa 节点共用，面板顶部会显示）。最多 64 个 Tsubasa 节点（`tsubasa-tun` 的 peers 上限；到 64 后加节点会报错，不会动已有的）。A 端 `att-tun` 有 iptables 入站隔离（只放 ESTABLISHED/RELATED、到 A 隧道地址的 UDP/9 注册包与 ICMP echo），B 不能借隧道访问 A 的本地服务。B 端部署完成时会各报一次“隧道接口已建”和“能 ping 通 A 隧道地址”（真探测）。注意：加/删任一 Tsubasa 节点都会重启 `att-tsubasa` 服务（tsubasa-tun 没有热加载 peers 的机制），**所有 Tsubasa 节点会断连约 10–20 秒**；直播或业务高峰时别加删节点。Tsubasa 开源版是 **PolyForm Noncommercial** 许可：非商业用途免费，商用需向作者取得授权；二进制和许可证放在 `/usr/local/bin/tsubasa-tun` 与 `/usr/local/share/licenses/att-tunnel/tsubasa/`。分享链接、订阅、出口探测、流量统计、SSH 直装和反向节点完全一样。

### IX 专线入口（Shadowsocks 2022，仅 TCP，v2.7.0 起）

给已有的节点加一条"不过墙"的专线入口：专线商把 `对外地址:对外端口` 的 TCP 四层透传到 A 机的 `监听IP:监听端口`，A 机的 Xray 增加一个 `shadowsocks` 入站（tag `ix-ss2022`，`2022-blake3-aes-256-gcm`，原生 TCP），每个启用的节点在专线入口上有一个独立密钥的用户（email = 节点名），直接复用现有的 `user → 出口` 路由；未匹配到节点的流量由 `ix-block`（blackhole）拒绝，不会从 A 直出。旧的 `vless://` 入口、链接和订阅**不变**；专线单独提供 `ss://` 链接和专线订阅。仅 TCP，UDP/QUIC 不走这个入口。

```bash
bash install.sh --ix-set 192.0.2.10 31000 ix.example.com 31001   # 监听IP 监听端口 对外地址 对外端口（首次生成服务端密钥）
bash install.sh --ix-enable LA01     # 为节点启用（生成该节点独立密钥）
bash install.sh --ix-disable LA01    # 停用（只删这个 SS 用户；旧 VLESS 链接不变）
bash install.sh --ix-link LA01       # 输出该节点的 ss:// 链接（SIP002，密码 = 服务端密钥:节点密钥）
bash install.sh --ix-status          # 查看配置与已启用节点
```

网页面板：顶部「IX 专线」按钮配置监听地址/端口与对外地址/端口；节点卡片上有「启用 IX 专线 / 停用 IX 专线」；「查看链接 / 出口命令」里对已启用的节点会多出 `ss://` 链接、专线订阅、二维码（旧的 vless 链接/订阅/二维码仍在）。专线订阅端点 `/ixsub/<token>`，与旧 `/sub/<token>` 分开。只改对外地址/端口不会重启 Xray（只有监听 IP/端口变化才重建入站并重启）；改监听时会尝试用本机防火墙放行端口，并提示在专线商侧配置 TCP 四层转发（不要 PROXY protocol / HTTP / TLS 终止）。

`ss://` 链接按 SIP022 生成（AEAD-2022 不允许把 userinfo 整体 base64url）：`method:percent-encoded(server_key:node_key)`。客户端导入后请关闭该节点的 UDP（专线只承载 TCP），部分客户端默认开启 UDP。

从开发分支或固定提交安装 A 端时，请同时设置 `ATT_RAW_URL=<该分支/提交的 install.sh URL>`（例如 `ATT_RAW_URL=https://raw.githubusercontent.com/dabao9037/att-tunnel/feat/ix-ss2022/install.sh`）：面板的脚本副本、生成的落地机命令和面板升级都按这个来源走；不设置时默认用 `main`，与当前脚本版本不一致时面板会拒绝管理节点。merged 到 main 之后无需设置。

状态自愈与保护：`ix.json` 缺失/损坏时，再次运行 `--ix-set` 会从现有 Xray 配置里恢复服务端密钥和已启用的节点用户（不会清空用户）；但 `--ix-enable/--ix-disable/--ix-link` 遇到损坏的 `ix.json` 会直接报错，不会误报成功。`ix.json` 缺 `nodes` 字段或某个节点缺密钥时，普通增删节点会报错而不是悄悄删掉其他专线用户。回滚失败时会保留备份目录（路径打印在报错里）方便手动恢复。IX 监听端口会校验与统计 API 端口、其他入站的冲突。

细节：配置在 `/etc/att-tunnel/ix.json`（0600），服务端密钥只生成一次并保持不变；每个节点启用时单独生成 32 字节密钥（`openssl rand -base64 32`）；最后一个用户停用后整个 `ix-ss2022` 入站、拒绝规则和 `ix-block` 出站会被删掉（Xray 的 shadowsocks 入站在 clients 为空时会进入单用户模式，必须删掉）。`validate_cfg` 会检查每个 SS 用户都有对应节点且出口 1:1、拒绝规则在所有节点规则之后、端口不与其他入站冲突。增删/启停都备份 `config.json` 和 `ix.json`，`xray -test` 通过才 apply，失败自动回滚。专线商若限制代理用途/加密流量，需按合同确认。

### 看对应关系 / 重新拿出口机命令

```bash
bash install.sh --list            # 节点 → 出口机 对应表
bash install.sh --exit-cmd node2  # 重新打印 node2 出口机的部署命令（换机、重装时用）
```

菜单 `4` 和 `6` 是同样的功能。

### 已部署的 A 端：一键平滑升级（菜单 `9`）

旧版只有一个叫 `portal` 的标签，所有节点共享它。升级会把标签改名为 `portal-<首个节点名>`，**bridge uuid 保持不变**，所以：

- 出口机（B）**不用重新部署**，老 token 继续有效
- 客户端**分享链接不变**，不用重新导入
- 原配置自动备份到 `config.json.bak-*`，服务起不来自动回滚

在 A 端跑脚本，**选菜单 `9`** 即可。它会先说明这次改什么、有几个节点共用出口、会重启服务断几秒，确认输 `yes` 才动手；已经是新结构就直接告诉你无需升级并列出对应表。非交互等价：

```bash
bash install.sh --migrate
```

加/删节点时也会自动先升级，所以不手动跑也不会在旧结构上叠新出口。

升级后，原先共享同一台出口机的多个节点仍然共享（升级不会凭空造出新出口机）。想让它们各走自己的出口机：先删掉多余的节点（菜单 `7`），再用菜单 `5` 每个重新加一台出口机。脚本会在自检和对应表里把这种共享情况标出来。

### 其他菜单

| 项 | 作用 |
|---|---|
| 3 | 看节点分享链接（标注每个节点的专属出口） |
| 4 | 节点 / 出口机 对应表 |
| 5 | 加一个节点（同时生成它专属出口机的部署命令） |
| 6 | 重新拿某节点的出口机部署命令 |
| 7 | 删除一个节点（连带它的出口绑定） |
| 8 | 运行自检 |
| 9 | 升级配置为 1:1 多出口结构（平滑，客户端不变） |
| 10 | SSH 迁到高位端口（可选，需你自己确认新端口能登录后才收 22） |
| 11 | 卸载（配置自动备份到 /root/att-tunnel-backup-*） |

命令行等价：`--server-a` / `--bridge TOKEN` / `--links` / `--list` / `--add NAME` / `--exit-cmd NAME` / `--del NAME` / `--migrate` / `--check`

### 删除节点

菜单 `7` 会列出现有节点及其出口，输名称或序号都行，确认后立刻生效：

```bash
bash install.sh --del node2   # 非交互指定
```

做了什么：从 `user-in` 的 clients 里摘掉该用户，删掉它专属的 bridge client，并清掉 `routing` 里对它的 portal 引用。改动走和加节点同一条 `apply_cfg` 路径 —— 先 `xray -test` 校验，原配置备份到 `config.json.bak-*`，服务起不来自动回滚。

对应的出口机会失去连接，**它上面的 att-tunnel 需要你自己去卸载**，否则它会一直重试拨号。

只在 A 端可用，B 端不存储用户。**最后一个节点不允许删**（入口没有 client 会导致 Xray 校验失败），要彻底停用请走菜单 `11` 卸载。

## 验收判据

逐个节点验收：连上后查出口 IP，**必须等于它对应那台出口机的实时公网 IP**。

- 显示 A 的 IP → 该节点的流量没进 portal（多半是没绑出口机）
- 两个节点查出同一个出口 IP → 它们共享了出口，不是 1:1

`xray -test` **查不出这两种错配**（实测三种错配全部返回 `Configuration OK`），所以脚本自带一层配置自检，在加/删节点和自检时都会跑：

| 错配 | 后果 | Xray 是否报错 |
|---|---|---|
| 节点没绑出口机 | 流量 fallthrough 到 `direct`，**从 A 出网，泄露 A 的 IP** | 否 |
| portal 标签重复 | 多条隧道间随机派流，出口 IP 不确定 | 否 |
| 路由指向不存在的标签 | 静默失效 | 否 |

## 实现上踩过的坑

这些都是实测踩出来的，不是照抄文档：

1. **`www.microsoft.com` 作 REALITY 回落域名会握手失败**（Xray 26.3.27 实测：AuthKey 双方匹配，但 TLS 在 Certificate 阶段中断）。现在预置列表与 NodeLite 的 `config/reality-targets.json` 完全同步（14 个），部署时逐个实测 TLS 1.3，不可用的自动跳过。2026-10-27 复测新增的 `www.hkstp.org`、`www.visitdubai.com`、`www.dm.gov.ae` 均通过 TLS 1.3、HTTP/2 和证书匹配。

2. **A 侧不能手写 `portal` 出站**。reverse 组件会自己注册 handler，手写会报 `"vnext" should have one and only one member`。

3. **配置文件必须 644**。官方 service 以 `nobody` 运行，从 `/tmp` mv 过来的 600 权限会导致 `permission denied` 启动失败。

4. **`xray -test` 按扩展名判断格式**，`mktemp` 不带后缀会报 `Failed to get format`。

5. **B 换 IP 后 A 侧会留一条僵死隧道**，portal 仍往里派流量，导致约 1/4 请求挂死。真正有效的是内核 `tcp_retries2`（默认 15 ≈ 15 分钟）。脚本设为 8（≈100 秒）；5 的回收更快（实测 6/8→10/10），但直播丢包时约 15–20 秒就会断流。WireGuard 节点的 `tcpUserTimeout` 也从 12 秒放宽到 60 秒。

7. **新版 Xray（26.4+）已移除旧 `reverse` 语法**。旧写法（顶层 `reverse.portals/bridges` + 虚拟域名路由）会直接报 `The feature "legacy reverse" has been removed`。新写法是在 VLESS user 上写 `"reverse": {"tag": "portal"}`，B 侧 outbound 必须用 simplified style（`address`/`port`/`id` 平铺，不能用 `vnext`）。脚本会自动探测用哪一代并生成对应配置。

8. **新版 freedom 对 `vless-reverse` 入站默认 block 全部流量**（源码 `getDefaultFinalRule` 里的反滥用设计）。表现是隧道 ESTAB 正常、路由也对，但流量全被 `blocked target ... blackholing` 。必须在 B 的 freedom 上显式写 `finalRules`（先 block `geoip:private` 再 `allow`）。

9. **不能用官方安装脚本升级别人的 Xray**。它会 stop/接管 `xray.service`（在只有面板自建服务的机器上直接报 `Unit xray.service not loaded` 并失败），而且它装的版本可能比你现有的**更旧**（实例：NodeLite 自带 26.6.27，官方脚本却装 26.3.27，属于降级）。现在改为直接拉 latest 二进制，并且**绝不覆盖非 `/usr/local/bin/xray` 的二进制**；若现有的太旧，另装一份到 `/usr/local/bin/xray` 专用。

10. **`xray -test` 不校验 reverse 的语义正确性**。多出口改造时实测（Xray 26.6.27）：节点没绑 portal、portal 标签重复、路由指向不存在的标签 —— 三种错配**全部返回 `Configuration OK`**。第一种最危险：流量会 fallthrough 到 `direct`，从 A 直接出网，用户端完全看不出异常，只是出口 IP 变成了 A。所以脚本自带 `validate_cfg` 这一层语义自检，在加/删节点、迁移和自检时都跑，`xray -test` 只当语法兜底。

11. **A 侧无法把单条 ESTAB 连接对应到具体节点**。多出口下只能比对「隧道连接数 vs 已绑定出口数」来判断有没有掉线或僵死，做不到逐节点显示在线状态。逐节点验收还是得靠客户端实测出口 IP。

6. **已装 Xray 的机器上原本会误报「安装 Xray 失败」**。原因有两层：安装输出被丢进 `/dev/null` 所以真实错误不可见；以及已有 xray 占着 443 时报错没说清怎么办。现在改为复用已有 xray + 打印官方脚本真实错误 + 列出 443 占用进程并给出解决办法。

## 已验证

在两台全新 Debian 12 容器上从零部署，Xray 26.3.27：

- A/B 双端部署成功，隧道 ESTAB 建立
- 真实客户端经 A(443 REALITY+XHTTP) → 反向隧道 → B 出网，**连续 12/12 次 HTTP 200**
- A 日志确认 `[user-in -> portal] email: node1`（用户流量确实走反向隧道）
- B 侧 `inbounds: []`，无任何用户入站监听
- 加节点后原节点不受影响（6/6）
- A 重启后 B 30 秒内自动重拨恢复
- B 换 IP 后自动重连（8/10，前 2 次是重拨窗口）
- 已装 Xray 的机器：复用现有 xray、正确探测 Reverse+XHTTP 支持、443 被占时给出可操作提示
- `ATT_PORT=8443` 自定义入口端口：端到端 10/10，分享链接与自检均正确显示 8443
- 默认 443 路径回归测试 10/10（无退化）
- SNI 换为 NodeLite 的 `www.atlasobscura.com` 后端到端 12/12；`ATT_SNI` 手动指定与无效域名自动回退均正常
- **与现有 xray 节点共存验证**：在一台已跑着 REALITY 节点（占着 443）的机器上安装 —— 安装前后对方配置 SHA256 / 服务状态 / MainPID 完全一致，原节点流量 6/6；新节点自动落到 8443 并 12/12；两节点同时可用各 5/5；卸载 att-tunnel 后原节点仍 6/6
- **新语法（VLESS Reverse Proxy）端到端 12/12**，包含 freedom finalRules 放行修正
- **NodeLite 场景验证**：机器上只有 `/opt/nodelite/bin/xray`（旧版）时，脚本另装一份新版到 `/usr/local/bin/xray` 专用，NodeLite 二进制 SHA256 前后完全一致，新节点 12/12

### v2.0.0（严格 1:1 多出口）

本轮改动在 Xray 26.6.27（脚本钉的版本）上做了 50 条断言的自动化测试，全部通过。每个生成的配置都用**真实 `xray -test`** 双重校验（含真实 REALITY 密钥）：

- 多 portal 结构（一个 `reverse-in` 挂多个 bridge client，各自独立 `reverse.tag`）配置合法
- `list_exits` 正确解析节点 → portal → 出口 uuid 三元组，识别未绑定节点
- 加节点：新节点拿到自己的 portal 和独立出口 uuid，已有节点绑定不变，Vision flow 正确继承，重名被拒
- 删节点：级联删掉它专属的 bridge client，空路由规则整条清掉，其他节点绑定不变
- 删节点的共享保护：遗留旧结构下多节点共用一个 portal 时，删其中一个**不会**删掉别人还在用的隧道
- 平滑升级：`portal` → `portal-node1`，**bridge uuid 与客户端 uuid 逐个比对未变**（所以 B 不用重部、链接不用重导），升级后不再重复触发
- 语义自检拦住三种 `xray -test` 放过的错配，并同时验证了 Xray 确实对它们返回 `Configuration OK`

尚未在真实多台 A/B 环境做端到端回归（本轮只有配置变换层的验证）。建议先在 A 端跑 `--list` 和 `--check` 看对应表与自检结果，再加第二台出口机。

**未验证**：真实 AT&T 线路上的丢包改善幅度（需要实际 AT&T 出口机）；不同云厂商安全组需自行放行 443 与反代端口。

## 注意

- 只在你自己的两台机器之间用。把住宅出口做成公开代理，IP 会很快被扫进公开代理库，价值不可逆损失。
- REALITY 私钥、VLESS Encryption 材料只留在服务器上，不外发不截图。
- 非空白环境先停手：如果 A 或 B 上已有服务占用 443 或反代端口，脚本会报错退出，不会覆盖未知服务。
- 仅限合法合规且获得授权的用途，遵守当地法律与服务商条款。

## License

MIT
