<h1 align="center">🔍 IP 验货单 · IP Checkup Nova</h1>

<p align="center">
  <a href="https://github.com/johnnyliat/IP-Checkup/releases"><img src="https://img.shields.io/github/v/release/johnnyliat/IP-Checkup?style=flat&label=version&color=1f2430" alt="Latest Release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License"></a>
</p>

<p align="center">
  <strong>让 AI 自己查、自己想、自己判断。</strong><br>
  AI 驱动的专业 IP 质量评估——只需一个 IP，查透它的底细。<br>
  零安装 · 零配置 · 零密钥
</p>

---

新买的 VPS、刚换的 IP，是机房、伪家宽，还是真家宽？检测站有的说住宅、有的说机房，究竟该信谁？

把公网 IP 交给能联网的 AI：它对照登记与路由原始记录、专业 IP 情报和公开安全记录，自己查、交叉核实、独立研判，再用人话讲明白——是什么类型、干不干净、邻居怎么样、质量怎么样。结论附可点击出处。**复制一段话，剩下的交给 AI。**

## 快速开始

找一个支持联网搜索和网页访问的 AI，复制下面的内容，填好 IP 后发送即可。也可以用[在线生成页](https://johnnyliat.github.io/IP-Checkup/)：输入 IP，自动生成完整文本，一键复制。

```text
IP：

完整阅读并严格执行 AUDIT.md（v1.5.3 固定版）：https://raw.githubusercontent.com/johnnyliat/IP-Checkup/v1.5.3/AUDIT.md
实际联网自主调查、交叉核实并独立研判。严格按唯一模板输出专业、清晰、可复核的中文验货单。
```

- **IP：** 本人或获授权的公网出口 IP，支持 IPv4 / IPv6。
- **使用建议：** 优先使用具备网页浏览和深度搜索能力的 AI。

先看一份[报告示例](docs/EXAMPLE.md)了解最终交付的样子。如果 AI 无法读取 GitHub，直接打开 [AUDIT.md](AUDIT.md)，复制全文或上传文件，再附上 IP 即可。

## 能查什么？

| 检查项目 | 你关心的问题 |
|---|---|
| 🏠 IP 类型 | 机房、伪家宽还是真家宽？为什么检测站标的「住宅」不一定是真家宽？ |
| 🧹 历史信誉 | 有没有公开举报、黑名单命中和黑历史？旧记录还算不算数？ |
| 👤 网络画像 | 更偏向家庭宽带、商业网络还是服务器托管？有没有代理痕迹？ |
| 👥 共享情况 | 是独享还是多人共用？实际人数能否核实？ |
| 🏘️ 同段环境 | IPv4 C 段（/24）256 个地址中有多少公开代理、Tor、VPN 和恶意名单记录？ |

## 为什么做这个项目？

平时买 VPS、换 IP，总要打开好几个检测网站，查归属、看信誉、翻论坛、搜商家评价。折腾一圈，有的网站说是住宅，有的说是机房，还有的直接甩给你一个分数，至于为什么，自己猜。

既然 AI 能联网查资料，干脆把自己平时验 IP 的方法整理出来：给它专业方向、可靠工具和判断经验，让它像懂网络的老手帮朋友验货一样，把证据查透、把冲突讲清、把结论说成人话。

- **先判类型：** 机房、伪家宽、真家宽是核心判断，给出倾向和把握；证据不足就如实说明，不硬下结论。
- **多方查证：** 登记、路由、专业情报、安全记录、C 段画像分层取证，不靠一家网站下结论；这家查不到就换一家，重要维度不轻易留未知。
- **讲清为什么：** 检测站只是取证渠道，结论是综合证据后的独立判断；标签和事实冲突时，解释冲突从哪来，不简单投票。
- **有据可查：** 重要结论附实际查证过的出处，事实、推断、未知分开写，想刨根问底可以自己点进去看。
- **只验 IP 本身：** 不评价商家与服务，不做用途适配和平台预测；全部精力压在 IP 质量这一件事上。

## 关于检测结果

双 ISP 不是房产证，静态 IP 也不代表没人跟你共用，检测站标「住宅」更不等于真有户人家在用这条线。

公开资料能帮你了解一个 IP 的背景，但未必能证明它实际接在哪、现在有几个人使用。资料充分时提供百分制综合评价（5 分为步进）；资料不足时不硬凑分数，照样给出判断。类型、质量、判断把握分开评价，未知不等于差，住宅标签也不等于好。

| 综合评分 | 评级 |
|---|---|
| 90–100 | 👑 夯 |
| 80–89 | 🔥 顶级 |
| 70–79 | 🏅 人上人 |
| 50–69 | 🗿 NPC |
| 0–49 | 💩 拉完了 |

**比起一个漂亮的分数，我更关心这个分数是怎么来的。**

## 项目结构

| 文件 | 作用 |
|---|---|
| [AUDIT.md](AUDIT.md) | 工作总指引：调查方法、证据纪律、评分原则和固定报告模板 |
| [docs/SOURCES.md](docs/SOURCES.md) | 情报工具地图：去哪里查、看什么字段、查不到怎么办 |
| [docs/KNOWLEDGE.md](docs/KNOWLEDGE.md) | 专业知识库：证据解释、冲突处理和研判经验 |
| [docs/EXAMPLE.md](docs/EXAMPLE.md) · [docs/VALIDATION.md](docs/VALIDATION.md) · [docs/DESIGN.md](docs/DESIGN.md) | 报告示例、验收方法与设计说明 |

## 使用须知

- 仅查询本人使用或获得授权的公网 IP；只查公开情报，不主动连接或扫描目标。
- 查询时 AI 会将 IP 提交给第三方公开查询服务，请在私聊中使用；对外分享前给地址和含地址的链接打码。
- 不需要提供服务器密码、账号、密钥或订单截图。
- 不测试网速、延迟和线路性能，综合评价不代表任何平台的内部风控结果，也不保证平台通过或解锁。
- 不同 AI 的联网能力和数据源访问权限不同，实际查询结果可能存在差异。

---

源于个人日常使用需求，欢迎使用，也欢迎 Fork 后按自己的习惯调整。

发现资料有误、查询来源失效，或者有更好的验货思路，欢迎提交 Issue。记得给真实 IP 和个人信息打码。

本项目链接认可 [LINUX DO](https://linux.do)、[NodeSeek](https://www.nodeseek.com/)、[NodeLoc](https://www.nodeloc.com/)、[SB](https://sb.sb/) 社区，并在社区分享与交流。

本项目采用 [MIT License](LICENSE)。

相关项目：[VPS搭子 · VPSDAZI](https://github.com/johnnyliat/vpsdazi) · [v2rayN 增强规则](https://github.com/johnnyliat/v2ray-rules-dat-enhanced) · [Shadowrocket 懒人配置 · DNS 分流](https://github.com/johnnyliat/shadowrocket-lazy-dns-split) · [v2rayN-DNS-Fix](https://github.com/johnnyliat/v2rayN-DNS-Fix)
