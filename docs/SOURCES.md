# 情报来源与调查导航

按问题选来源，不打卡。核心入口已在 AUDIT 情报导航给出；本文件展开每个来源查什么、看什么字段、能证明什么、失败换谁。来源可靠性按问题判断：权威性 × 与问题的相关性 × 目标级别 × 时效性 × 可追溯性。官方原始数据回答登记与路由最权威，商业情报回答用途与代理更合适，安全情报回答滥用记录最直接，综合站只作线索与补充，商家宣传只作待核实线索。

验证状态为 2026-12-23（北京时间）实测：标注「已验证可读」的路径实际取得了目标 IP 字段；「页面可达」只打开了页面、未取得结果字段，不算查证；「未验证」未确认可读性，不作常规路线。状态会随站点变化失效，读不到时换替代来源，不要把失败写成无记录。

## 一、地址注册与资源归属

### RDAP（五大注册机构）
- 数据范围：地址分配资源（网段级登记，取最具体记录）。
- 性质：官方原始登记数据。查询：`rdap.org/ip/{IP}` 自动跳转对应注册机构；也可直查 `rdap.arin.net/registry/ip/{IP}`（北美）、`rdap.apnic.net/ip/{IP}`（亚太）、`rdap.db.ripe.net/ip/{IP}`（欧洲及相关区域）、`rdap.lacnic.net/rdap/ip/{IP}`（拉丁美洲及加勒比）、`rdap.afrinic.net/rdap/ip/{IP}`（非洲）。
- 看什么：最具体分配记录的网段、登记主体、国家、分配类型、备注（宽带地址池常在此写明）、登记与变更时间。不要停在母段大记录。
- 能证明：资源登记归属与地址池性质。不能证明：物理部署、实际使用者、当前用途。
- 替代：HE BGP 的注册信息、RIPEstat 地址层级。状态：已验证可读（JSON）。

## 二、BGP 路由与历史变化

### RIPEstat
- 数据范围：路由前缀与起源网络；历史为时间线观测。
- 性质：RIPE NCC 路由观测原始数据。查询：当前路由 `stat.ripe.net/data/network-info/data.json?resource={IP}`；路由历史 `stat.ripe.net/data/routing-history/data.json?resource={前缀}`。
- 看什么：起源 ASN、宣告前缀、历史起源与变化时间、路由可见性。历史多起源不等于当前同时广播；路由稳定只证明路由稳定。
- 替代：HE BGP。状态：已验证可读（JSON）。

### Hurricane Electric BGP Toolkit
- 数据范围：路由前缀、起源 ASN 与注册主体。
- 性质：路由观测与注册汇总。查询：`bgp.he.net/net/{前缀}`。
- 看什么：起源 ASN 与其注册主体、前缀注册主体、IRR/RPKI 有效性。登记主体与起源主体不一致是多层身份的常见形态，不直接等于伪家宽。
- 替代：RIPEstat。状态：已验证可读（页面字段）。

## 三、专业 IP 情报与网络类型

### Layer3 Intel
- 数据范围：分类与标记为目标 IP 级；proxy_map 为同 /24 网段统计；routing 为前缀级。
- 性质：ISP Proxy 专项商业情报。查询：`api.layer3intel.com/open/{IP}`（JSON）。
- 看什么：type 分类（residential/isp_proxy/hosting/datacenter_proxy 等）、proxy/hosting 标记、network 的 ASN 与公司、routing 的起源数与当前起源起始、proxy_map 同 /24 代理出口计数。风险分可能仅由代理属性触发，不等于恶意；同段计数是网段级数据，不代表目标本身。
- 替代：IP2Location、IPinfo。状态：已验证可读（JSON）。

### IPinfo
- 数据范围：目标 IP 的范围与公司信息；AS 类型为 ASN 级组织分类。
- 性质：商业情报。查询：`ipinfo.io/{IP}`。
- 看什么：ASN 与 AS 类型、Company、地址范围、Privacy 与 Hosting/代理识别、定位。AS 类型与 Company 类型是组织分类，不是物理接入证明；未检出代理不等于不存在。
- 替代：IPregistry、ipapi.is。状态：已验证可读（页面字段）。

### IP2Location 演示
- 数据范围：目标 IP 级用途与代理标记；as_usage_type 为 ASN 级。
- 性质：商业情报。查询：`ip2location.com/demo/{IP}`，页面内嵌 JSON。
- 看什么：usage_type（如 DCH 数据中心、ISP）、as_usage_type、proxy.proxy_type 与 is_data_center/is_residential_proxy、fraud_score。AS 用途与地址用途可以不一致，分别理解。
- 替代：Layer3 Intel。状态：已验证可读（页面内嵌 JSON）。

### ipapi.is
- 数据范围：目标 IP 级基础字段。
- 性质：商业情报 JSON 接口。查询：`api.ipapi.is?q={IP}`。
- 看什么：公司、ASN、定位。免费层实测只返回基础字段，代理等深度字段可能缺失，缺失不等于未检出。
- 替代：IPinfo。状态：已验证可读（JSON，字段有限）。

### IPregistry
- 数据范围：目标 IP 级标记；AS 类型为 ASN 级组织分类。
- 性质：商业情报。查询：`ipregistry.co/{IP}`。
- 看什么：AS 类型与组织、Route、Anonymizing 与 VPN/Proxy/Abuser/Threat 标记。标记是该库推断，与其他库冲突时比较口径，不投票。
- 替代：IPinfo、Scamalytics。状态：已验证可读（页面字段）。

### MaxMind（补充，未验证为常规路线）
- 性质：权威商业情报，字段模型见 KNOWLEDGE。官方演示 `maxmind.com/en/geoip-web-services-demo/{IP}` 免费字段有限且需交互，文本抓取实测为空；完整 User Type、User Count、Static IP Score、匿名网络数据在付费产品内。能交互读取时作高质量补充，读不到不算查证。
- 状态：页面可达，字段未验证。

## 四、安全信誉与历史滥用

### AbuseIPDB
- 数据范围：目标 IP 级举报记录。
- 性质：社区举报数据库。查询：`abuseipdb.com/check/{IP}`（网页直达；其 API 需密钥，不要把 API 地址当公开接口）。
- 看什么：举报次数、类别、最近举报时间、滥用置信度。无举报只说明该库无记录；旧举报结合事件性质与时间判断，不等于当前使用者有问题。
- 替代：Spamhaus、Scamalytics 外部黑名单。状态：已验证可读（页面字段）。

### Spamhaus
- 数据范围：目标 IP 或其所属范围的名单收录，注意区分单 IP 与整段。
- 性质：专业安全情报。查询：`check.spamhaus.org/listed/?searchterm={IP}`。
- 看什么：具体名单类型——SBL 垃圾邮件及相关恶意资源、XBL 被入侵或感染设备、CSS 垃圾邮件发送活动、PBL 邮件直投政策限制（正常家宽常见，不等于恶意）；收录的是单 IP 还是整个范围。
- 替代：Scamalytics 外部黑名单汇总、MXToolbox（需交互）。状态：已验证可读（页面字段）。

### Scamalytics
- 数据范围：欺诈分可能为运营商级推断；外部黑名单为目标 IP 级。
- 性质：商业欺诈情报。查询：`scamalytics.com/ip/{IP}`。
- 看什么：欺诈分及其依据（可能是运营商级推断而非目标级观测，页面会说明）、外部黑名单命中、Server/代理标记。分数不是目标行为记录。
- 替代：AbuseIPDB、Spamhaus。状态：已验证可读（页面字段）。

### 其他安全来源（未验证）
Cisco Talos、GreyNoise、MXToolbox 需交互或本次未确认可读性，只作信誉争议时的补充尝试，读不到结果不算查证，换已验证来源。

## 五、同段环境与综合检测（补充层）

综合站覆盖广、多为二次加工且可能同上游，只作画像、同段与线索补充，不作类型裁判；多个综合站结论相同可能只是一份数据。动态页面读不到结果字段不算查证。

- Net.Coffee `ip.net.coffee/ip/{IP}`：信任评分、人机流量占比、/24 热度、DNSBL 汇总。状态：已验证可读（缓存快照字段；评分口径为本站模型，不直接采用）。
- IPLark `iplark.com/{IP}`：同段画像。状态：页面可达，本次抓取被拒，未取得字段。
- 1ms.dog `ipqs.1ms.dog/zh-cn/?ip={IP}`、IPPure `ippure.com/?ip={IP}`、Ping0 `ping0.cc/ip/{IP}`、IPFinal `ipfinal.com/ip?q={IP}`：综合检测，动态渲染为主。状态：页面可达，未取得结果字段，能交互读取时再用。

同段数据看清统计范围、样本与时间窗：累计历史观测不等于当前状态，邻居记录不归责目标。

## 六、实际性能（边界）

延迟、抖动、丢包、晚高峰表现只能靠目标网络的实际测量（如 Cloudflare Speed Test 测自己的出口），公开 IP 数据库给不出。没有用户实测数据时写未知，不推断、不扣分；不主动连接或扫描目标 IP。
