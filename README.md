<h1 align="center">🔍 IP 验货单 · IP-Checkup</h1>

<p align="center">
  <a href="https://github.com/johnnyliat/IP-Checkup/releases"><img src="https://img.shields.io/github/v/release/johnnyliat/IP-Checkup?style=flat&label=version&color=1f2430" alt="Latest Release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License"></a>
</p>

<p align="center">
  <strong>只需一个 IP，让 AI 查透它的底细。</strong><br>
  专注公网 IPv4 验货 · 零安装 · 零配置 · 零密钥
</p>

---

平时买 VPS、换 IP，总要打开好几个检测站。这个说住宅，那个说机房，还有的直接甩给你一个分数，至于为什么，自己猜。

干脆把自己平时验 IP 的方法整理出来，给 AI 调查方向、情报工具和判断经验，让它自己查、自己想、自己判断，像懂行的朋友一样，把 IP 的底细讲明白。重要结论附出处，想刨根问底也能自己查。

## 快速开始

**[在线生成验货指令](https://johnnyliat.github.io/IP-Checkup/) · [看看报告长什么样](docs/EXAMPLE.md)**

输入一个公网 IPv4，生成指令并发送给能联网搜索、访问网页的 AI。也可以直接复制下面的内容，填好 IP 后发送：

```text
IP：

完整阅读并严格执行 AUDIT.md（v1.5.5 固定版）：https://raw.githubusercontent.com/johnnyliat/IP-Checkup/v1.5.5/AUDIT.md
实际联网自主调查、交叉核实并独立研判。严格按唯一模板输出专业、清晰、可复核的中文验货单。
```

仅支持本人使用或获授权的单个公网 IPv4。若 AI 无法读取 GitHub，可打开 [AUDIT.md](AUDIT.md)，复制全文或上传文件，再附上 IP。

## 能查什么？

| 检查项目 | 你关心的问题 |
|---|---|
| 🏠 IP 类型 | 机房、伪家宽还是真家宽？凭什么这么判断？ |
| 🧹 历史信誉 | 有没有滥用举报、黑名单记录？过去的问题现在还值得担心吗？ |
| 👤 网络画像 | 是什么网络、怎么接入的？有没有代理痕迹？ |
| 👥 共享情况 | 有没有多人共用的迹象？能否确认独享？ |
| 🏘️ 同段环境 | 同一 /24（俗称 C 段）的 256 个地址中，公开情报显示哪些代理、Tor、VPN 和恶意名单记录？ |

## 不只是查个分数

- **追查底细：** 对照地址登记、实际路由、专业 IP 情报和安全记录，不靠住宅标签判定真假家宽。
- **独立判断：** 多方核实，遇到冲突就找原因，查不到就换个来源，不照搬检测站的结论。
- **讲明白：** 用人话解释关键证据、实际优缺点和未知之处，重要结论附可复核的出处。

## 关于检测结果

双 ISP 不是房产证，静态 IP 也不代表没人跟你共用。真家宽不一定是好 IP，机房 IP 也不一定差，邻居的账更不能算到它头上。

资料充分时给出百分制综合评价，每 5 分一档；资料不足就如实说明，不硬判、不凑分。IP 类型、质量和结论可信程度分开评价，未知不等于差。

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
| [AUDIT.md](AUDIT.md) | 工作指引：调查方法、证据标准、评分原则与报告模板 |
| [docs/SOURCES.md](docs/SOURCES.md) | 情报工具地图：去哪查、查什么、查不到怎么办 |
| [docs/KNOWLEDGE.md](docs/KNOWLEDGE.md) | 专业知识库：理解证据、处理冲突与研判经验 |

| [docs/index.html](docs/index.html) | 调用文本生成页：输入 IP 自动生成指令 |

其他文档：[报告示例](docs/EXAMPLE.md) · [验收方法](docs/VALIDATION.md) · [设计说明](docs/DESIGN.md)

## 使用须知

- 只查公开情报，不主动连接或扫描目标；无需提供密码、账号、密钥或订单截图。
- 查询时 AI 会将 IP 提交给第三方查询服务。建议私聊使用，分享报告前记得给 IP 和含 IP 的链接打码。
- 只验 IP 本身，不评价商家、不测线路性能、不推荐用途，也不预测或保证平台风控通过与解锁。
- 公开情报未必能证明实际接入位置或共享人数；不同 AI 的联网能力和数据访问权限也会影响结果。

---

个人自用的小项目，欢迎使用、Fork。发现资料有误、来源失效，或有更好的验货思路，欢迎提交 Issue，记得给真实 IP 和个人信息打码。

社区交流：[LINUX DO](https://linux.do) · [NodeSeek](https://www.nodeseek.com/) · [NodeLoc](https://www.nodeloc.com/) · [SB](https://sb.sb/)

相关项目：[VPS搭子 · VPSDAZI](https://github.com/johnnyliat/vpsdazi) · [v2rayN 增强规则](https://github.com/johnnyliat/v2ray-rules-dat-enhanced) · [Shadowrocket 懒人配置 · DNS 分流](https://github.com/johnnyliat/shadowrocket-lazy-dns-split) · [v2rayN-DNS-Fix](https://github.com/johnnyliat/v2rayN-DNS-Fix)

[MIT License](LICENSE)
