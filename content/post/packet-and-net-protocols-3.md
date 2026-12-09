---
date: 2026-12-09T18:08:53+08:00
draft: false
title: 你的数据包长什么样？代理协议的报文结构及流量特征分析（三）
slug: packet-and-net-protocols-3
tags:
  - 抓包
  - 网络协议
  - 网络基础
categories:
  - 技术
image:
---

## 必要的基础知识(三)

### Encrypted ClientHello (ECH)

前面我们已经看到，HTTPS 虽然能够加密传输内容，但传统 TLS 握手阶段 `ClientHello` 中的 **SNI** 还是明文的，谁都能看见你访问了哪个网站。**ECH** 就是为了解决这个问题，对 `ClientHello` 加密避免 SNI 暴露。

可以把 ECH 理解为 **双层 ClientHello**：客户端构造一份包含真实 SNI 的内部 `ClientHelloInner`，给它加密，同时发送一份对外可见的外部 `ClientHelloOuter`，写着 ECH 的 SNI 明文公共域名。

![image.png](https://imgu.falnsakura.top/PicGo/2026/11/3021c5eaaaa672da73a3aab48a0cd1e4.webp)

#### ECH 完整握手与工作流程

ECH 的难点在于：**在未与服务器建立 TLS 连接前，客户端如何获取加密 `ClientHelloInner` 的公钥？**

这一问题依赖于安全的 DNS 记录（HTTPS / SVCB 记录，配合DoT 或 DoH）与 **HPKE（混合公钥加密标准）**。

![image.png](https://imgu.falnsakura.top/PicGo/2026/11/e00947ac0ac1de1b72ee05549e237f35.webp)

1. 密钥分发（DNS HTTPS 记录）
	客户端通过 **DoH（DNS over HTTPS）** 或 **DoT（DNS over TLS）** 向受信任的 DNS 服务器请求目标域名的 `HTTPS` 或 `SVCB`记录。 返回的参数中包含 `ech` 字段（ `ECHConfigList`）：
	- **Public Name**：外层公共域名（如 `cloudflare-ech.com`）。
	- **HPKE 公钥**：服务端用于 ECH 的非对称公钥。
	- **支持的 KEM/KDF/AEAD 算法**：如 `DHKEM(X25519, HKDF-SHA256)` + `AES-128-GCM`。
   > 如果 DNS 请求仍使用传统的明文 UDP 53 端口，中间人依然可以通过 DNS 嗅探出用户访问的目标，因此 **ECH 必须配合 DoH/DoT 使用**。

2. HPKE 混合公钥加密
	客户端提取 `ECHConfigList` 中的服务端公钥，通过 HPKE 协议派生出对称加密密钥，再用 AEAD 算法将包含真实 SNI、真实 ALPN 等敏感字段的 `ClientHelloInner` 序列化并加密。然后客户端将这段 Payload 和 HPKE 临时公钥（Encapsulated Key, `enc`）打包进 `encrypted_client_hello`  extensions，塞入外层的 **`ClientHelloOuter`**（比如下面图里的明文 SNI 就是 `cloudflare-ech.com`）发往服务端。

3. 服务端处理与回退
	前面的 CDN 或者网关收到 `ClientHelloOuter`：
	- **解密成功**：网关用本地私钥解开 `encrypted_client_hello`，还原出 `ClientHelloInner`。随后扔掉 `ClientHelloOuter`，内部重置握手状态，直接用 `ClientHelloInner` 的真实 SNI 继续完成后续的 TLS 握手。
	- **解密失败（配置过期或公钥轮换）**：如果客户端缓存的 ECH 公钥已被淘汰，服务端会退会用 `ClientHelloOuter` 的公共域名证书完成外层握手，并在加密后的 `EncryptedExtensions` 中下发最新的 `retry_configs`（ `ECHConfigList`），让客户端重新发起连接。

![image.png](https://imgu.falnsakura.top/PicGo/2026/11/d11e91c7abaebdd1bd8958f031f8dd01.webp)

这是 Cloudflare 的 ECH，原本不加密的 SNI 不可见，外部只能看到 `cloudflare-ech.com`。

![image.png](https://imgu.falnsakura.top/PicGo/2026/11/5aac67111af6fbd9bcc9503533ae9c7d.png)

#### QUIC 的握手包为什么会暴露 SNI？

虽然 QUIC 的握手包经过了加密，但 **QUIC Initial 包的加密密钥是公开的**。QUIC 发第一个包的时候，为了**防止路由器和中间件僵化（网络设备偷看并死记硬背协议明文字段）**，QUIC 规定使用客户端明文发出的 目标连接 ID (`DCID`)，结合 RFC 文档里写死的固定 Salt，通过 HKDF 派生初始密钥来加密 `ClientHello`。任何 DPI 设备只要代入算一下，就能解开 QUIC 的 `Initial` 包，看到里面 `ClientHello` 的明文 SNI (除非开启了 ECH)。

### 连接复用、保活与填充

#### 连接复用

第一篇提到过，建立一条安全连接的开销极高（TCP 握手 1-RTT + TLS 1.3 握手 1-RTT + TCP 慢启动拥塞窗口）。连接复用的核心目标是尽可能减少新连接的握手延迟（RTT）与握手次数。它在网络分层中存在多级实现：

- 连接池复用：同一条 TCP/TLS 连接反复使用，不用每次重新握手。省掉 TCP 三次握手和 TLS 握手，也避免短时间内向同一个 `IP:端口` 反复发起大量 TLS 握手这种明显的行为特征。

- 应用层多路复用：一条连接里同时跑多个逻辑流，每个流有自己的 ID。典型实现有 HTTP/2 的 stream 、Mux.Cool、smux/yamux、。

- 传输层多路复用：前面提到的 QUIC 就是一条 QUIC 连接里可以同时开很多个 Stream，每个 Stream 有独立的顺序和重传。某个 Stream 丢包，只阻塞它自己，其他 Stream 正常。这正好解决了前面说的 TCP 的队头阻塞问题。HTTP/2 在应用层有多个流，但底层还是一条 TCP，丢一个包全部需要等重传。
 
#### 保活机制

既然长连接与多路复用需要让连接长时间保持开启，那么在没有业务数据传输的空闲期，如何确认对面是不是活着的？又如何防止中间设备（家用路由器 NAT、运营商 CGNAT、防火墙）因为会话空闲超时掐断连接？这就需要**保活机制**。

- **TCP 传输层 Keepalive**
    
    TCP Keepalive 由操作系统内核协议栈维护，需通过 Socket 选项 `SO_KEEPALIVE` 开启。当连接空闲时间超过阈值时，本地内核会自动发送一个不含有效载荷的探测 `ACK` 包，其序列号被刻意设为当前未确认序号减一（$\text{Seq} = \text{SND.UNA} - 1$），存活的对端收到后会回送一个正常的 `ACK`。
    
    在 Linux 系统中，这一行为由三个内核参数控制：
    
    - `tcp_keepalive_time`（默认 7200 秒 / 2 小时）：连接空闲多久后发起首次保活探测。
    - `tcp_keepalive_intvl`（默认 75 秒）：未收到响应时，后续探测包的重发间隔。
    - `tcp_keepalive_probes`（默认 9 次）：连续无响应达到该次数后，内核判定连接失效，向应用层返回 `ETIMEDOUT` 错误。
	    它的核心作用有两点：一是**检测静默死链**（如对端断电、内核崩溃、网线脱落等未发 `FIN` 包的异常断连）；二是**维持 NAT 映射表**，防止家用路由器或运营商 CGNAT 因空闲超时（通常仅数十秒至数分钟）抹除映射记录而丢弃后续入站流量。
	    
- **应用层心跳**
    
    系统默认的 TCP Keepalive 探测周期过长，赶不上 NAT 超时，也无法识别 `操作系统内核仍在线，但上层服务进程已死锁或假死` 的故障。因此现代协议普遍在应用层实现专属心跳，例如 WebSocket 的 `Ping/Pong`、HTTP/2 的 `PING` 、OpenVPN 的 `keepalive` 指令，以及 AnyTLS v2 专门强化的超时管理与心跳包机制。
    
> 如果一条长连接每隔固定 30 秒就准时互发一个固定 16 字节的心跳包，这种特征非常明显。优秀的现代代理协议在设计心跳时，都会引入**时间抖动（Jitter，比如 15~45 秒随机间隔）** 与 **随机 Padding。

#### 三、 填充机制（Padding）

在加密协议中，密文经过加密并不等于完全隐藏信息。**密文的字节长度本身就是一种严重的数据泄露**。Padding 从密码学数学要求演进为了抵御**流量分析**的关键手段。

##### 1. 密码学分组对齐填充

在 TLS 1.2 及更早版本中，使用 CBC 模式的分组对称加密（如 `AES-CBC`）时，明文必须被补齐到分组大小（如 16 字节）的整数倍。**PKCS#7 填充标准**：若缺 $K$ 个字节（$1 \le K \le 16$），则在尾部追加 $K$ 个值为 $K$ 的字节（如差 3 个字节时，追加 `0x03 0x03 0x03`）。

然而在早期 MAC-then-Encrypt 的设计下，如果接收端对`填充格式错误`与`MAC 校验失败`返回了不同的错误码，甚至仅表现出微小的处理耗时差异（计时侧信道），攻击者就能逐字节篡改密文并试探服务端反馈，像猜谜一样完整逆推出明文，这就是**填充预言机攻击**（Padding Oracle Attack，代表案例如 Vaudenay 攻击、POODLE 攻击与 Lucky 13 漏洞）。到了 TLS 1.3，协议彻底废除了 CBC 模式，强制全面采用原生带认证标签的 **AEAD** 如 `AES-GCM`、`ChaCha20-Poly1305`，彻底修复了这一攻击面。

##### 2. TLS 1.3 与 ECH 的隐私填充

即使攻击者无法解密 AEAD，他们也能通过抓包分析包的大小和序列、发送时间间隔以及尺寸指纹推算内容，现代协议专门设计了 Padding：

- **TLS 1.3 记录层填充**：TLS 1.3 对记录层做了统一封装，明文尾部 1 字节真实 `ContentType`，后面按需拼接任意数量的 `0x00` Padding，再整体送入 AEAD 加密；而外层记录头部的类型字段则统一固定为 `0x17`（Application Data）。窃听者既无法从外层分辨该报文究竟是握手（Handshake）、告警（Alert）还是应用数据，也无法借密文长度反推真实明文尺寸。
![image.png](https://imgu.falnsakura.top/PicGo/2026/11/c08f9684cb95c63fb0f3255d8b4bdf8e.webp)

- **ECH 长度对齐填充**：ECH 中，`ClientHelloInner` 是真实域名。如果访问短域名 `a.com` 产生的密文是 300 字节，访问 `internal-confidential-service.bank.com` 产生的密文是 340 字节，审查设备仍可凭长度缩小猜测范围。因此 ECH 规范强制要求在 `ClientHelloInner` 内插入 `Padding` 扩展，将内层统一 Padding 到固定的阶梯长度（如按 32 / 128 字节对齐或补齐至最大域名长度），抹平域名长度差异。

TLS 加密了内容，但不隐藏每条记录的长度和时序。代理最大的问题是 TLS in TLS：用户访问 HTTPS 网站时，内层 TLS 握手（ClientHello、证书、Finished 等）的长度序列会被外层封装带出去，形成可识别的模式。USENIX Security 2024 有一篇专门研究这个的论文 [Fingerprinting Obfuscated Proxy Traffic with Encapsulated TLS Handshakes](https://www.usenix.org/conference/usenixsecurity24/presentation/xue-fingerprinting)。

填充就是把这些包 Padding 或切片，打乱长度序列。只填前几个包是常见做法，因为握手阶段特征最明显，全程填充太浪费带宽。

比如第四篇的代理协议：

- xtls-vision：对内层 TLS 握手包 Padding，握手结束后直接裸转发（不再双层加密）。
- AnyTLS：默认 `stop=8`，只处理前 8 个包，第 0 个包填到 30 字节，服务端发现客户端方案的 md5 不一致时，会通过 `cmdUpdatePaddingScheme` 下发新方案。 
- XHTTP：在 HTTP 层用 `xPaddingBytes` 配置给请求加随机长度填充 。
- SS-2022：首个请求里有变长 padding，旧版 AEAD 没有。

### 流量特征与指纹

#### 被动流量分析

内容加密了，下面这些依然可见：

- **IP、端口、ASN**：比如家宽用户长连接大流量持续访问海外 IDC 的 IP。
- **SNI**：ClientHello 里是明文，只有 ECH 能加密。QUIC 的 Initial 包也能被解开读 SNI。
- **包长、方向、时序**：前面提到过的 TLS-in-TLS 嵌套长度序列就属于这一类。
- **连接行为**：同一 `IP:端口` 上的连接数、持续时间、上下行比、心跳间隔。

#### DPI 深度包检测

DPI 的做法大致有三种：固定字节规则（比如 OpenVPN 握手的固定特征字节）、解析握手包并提取客户端指纹（读 ClientHello 字段，JA3/JA4 指纹）、统计启发式（熵、可打印字符比例）。

GFW 对全加密流量的检测（[USENIX Security 2023](https://www.usenix.org/conference/usenixsecurity23/presentation/wu-mingshi)，[nsf](https://par.nsf.gov//servlets/purl/10461783)）：

- **反向豁免**：GFW 用了一套启发式豁免规则，先把符合常见协议特征、不像全加密随机流的连接放行，再将未被豁免的剩余可疑流量封掉。
    
- **统计判据与误伤率**：这套豁免规则综合了常见明文/TLS 协议包指纹、比特置位比例，以及可打印 ASCII 字符的数量、占比和连续分布位置。若 gfw 无差别启用该规则，大约会有 **0.6%** 的正常网络流量被误伤。
    
- **被动拦截**：在此之前，针对 Shadowsocks 等无特征协议的精准识别长期依赖 被动筛选 + 主动探测，而该机制首次证明了仅凭纯被动流量分析即可实现大规模实时阻断。
    
- **纯随机本身就是特征**：传统混淆协议追求的“无特征，在统计视角下其实等同于看起来像纯随机。在真实互联网中，绝大多数合法协议都带有明文头部或固定结构，从第一字节起就呈现高熵纯随机分布的数据流反而鹤立鸡群。

后续观测表明，出于误伤成本或策略调整考量，这种针对纯随机流量的动态一刀切好像不再常态化开启。

#### 主动探测

被动分析标记可疑之后，审查系统往往会触发**主动探测**：由探测节点伪装成客户端，主动给可疑的目标服务器 `IP:端口` 发送重放报文、畸形包或各类协议的试探握手包，根据服务端的响应差异（如报错关闭连接的时机、TCP `RST`/`FIN` 行为、超时时长）来确认代理服务类型。

这也是为什么现代抗审查协议格外重视**认证失败后的 Fallback 与防探测设计**。Trojan 和 VLESS-Reality 在收到未通过身份验证的探测包后，直接转发到或伪装成真实的正常 HTTPS 网站，让主动探测看到的响应和普通 Web 服务器一样。