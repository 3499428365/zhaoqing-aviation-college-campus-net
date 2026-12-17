# 广东肇庆航空职业学院 · 校园网认证绕过（实测记录）

> Guangdong Zhaoqing Aviation Vocational College (ZQAVC) · campus WiFi captive-portal bypass
> 关键词：肇庆航院 / 肇庆航空 / ZQAVC / WIFI-5G / bossWeb / `<BRAS_NAME>` / 校园网认证

> 本校专属：把这所学校宿舍 WiFi（`WIFI-5G`）的认证体系拆开、跑通、写成能双击用的工具。
> 从"连上 WiFi 但上不了网"，到九条死路，到最后一击，到 `generate_204` 返回 204 的全过程。
>
> **只对广东肇庆航空职业学院这套 `bossWeb` 门户有效**。别的学校是另一套系统，先看 [docs/10-telecom-portal.md](docs/10-telecom-portal.md) 判断。

> **⚠️ 2026-12 更新：原「访客登记免审核、自助取号后一键认证」的方法已经失效。** 本文档保留为历史实测记录与安全复盘，请不要再按旧步骤尝试。最近一次实践、事故经过与失效原因见下方 [近期实践记录与现状（2026-12）](#近期实践记录与现状2026-12)。

## 本校速查

| 项 | 值 |
|---|---|
| WiFi | `WIFI-5G`（开放，无加密） |
| 认证门户 | `http://<PORTAL_HOST>:<PORTAL_PORT>`（`bossWebV1.0.1`） |
| BRAS | `<BRAS_HOST>`（`axe_bras/1.0`） |
| 认证页常量 | `wlanacip=<BRAS_HOST>` · `wlanacname=<BRAS_NAME>` · `vlan=<VLAN_ID>` |
| 一键上网 | 双击 `oneclick/zqavc.bat` |
| 详细校情 | [docs/11-zqavc.md](docs/11-zqavc.md) |

> **⚠️ 本仓库内容由 AI 辅助生成。**
> 文档与脚本是 AI 生成的初稿，再经本机实测校订；实测数据真实，但 AI 撰写的解释、定级、建议可能有错，
> 请以你自己的复核为准。完整条款见 [DISCLAIMER.md](DISCLAIMER.md)。


> **只想用，不想看文档？** 下载一个文件双击就行：[`oneclick/START-HERE.bat`](oneclick/START-HERE.bat)
> （Windows，零安装、只读探测，跑完自动生成报告）
> **给别的学校的朋友**：把这一个文件发过去，双击 → 出 `probe-*.txt` → 他把报告发回来即可。
> 三步走图解放这儿 → [GET-STARTED.md](GET-STARTED.md)
## 不想麻烦？直接下载，双击就完事

不用看文档、不用装任何东西（Windows 自带 PowerShell 5.1 就够）：

| 我要 | 直接下这个文件 | 双击之后 |
|---|---|---|
| **连上网** | [**zqavc.bat**](https://github.com/3499428365/zhaoqing-aviation-college-campus-net/releases/download/v0.5.2/zqavc.bat)（22 KB，单文件自带全部代码） | 自动认证，打印账号密码，看到 `[+] 出口已连通 (204)` 就通了 |
| **看看网络怎么样** | [**net-check.bat**](https://github.com/3499428365/zhaoqing-aviation-college-campus-net/releases/download/v0.5.2/net-check.bat)（约 19 KB，单文件自带全部代码） | 出七节报告：本机信息 / 认证状态 / 延迟 / DNS / 测速 / 出口 / **限速检测** |

下载方式：**点一下链接就直接存进「下载」文件夹**（Release 附件，浏览器不会把脚本当网页打开）。
也可以从 [Releases 页面](https://github.com/3499428365/zhaoqing-aviation-college-campus-net/releases) 手动挑文件。

> 两个文件都是**单文件自解压**（`certutil` 把内嵌脚本解到 `%TEMP%` 再跑，跑完自己删掉），不需要配套文件、不写注册表、不装驱动。
> 认证书包里已经预设本校门户 `<PORTAL_HOST>:<PORTAL_PORT>` + `<BRAS_NAME>` + `<VLAN_ID>`，换学校的朋友请走 [GET-STARTED.md](GET-STARTED.md)。（真实地址已脱敏为占位符。）

## 近期实践记录与现状（2026-12）

> 本节记录 2026-12-17 的最近一次实践与复盘，只写已经核实的事实；所有具体地址、账号、口令、设备标识均以 `<占位符>` 表示。

### 背景与目的

学校宿舍 WiFi 的认证由 `bossWeb` 门户与 BRAS 联动完成。本仓库最初的目的，是让没有购买校园网套餐的笔记本通过认证正常上网；后来这套方法被用于多台设备免费使用校园网：每台设备各自取一个访客号并完成认证，认证一次后本机 MAC 进入免认证名单，换设备时再取一个新号。

### 曾用的方法

1. 连接宿舍 `WIFI-5G`，拿到本机地址与认证页参数。
2. 调用访客登记接口 `GET /api/visitor-input/-1.do`、`POST /api/visitor-input.do`（form-urlencoded）。接口把授权人硬编码为系统级标识，页面声称「待管理员审核」，实际提交未审核就当场返回访客手机号与口令，并带 2 小时时限。
3. 用返回的访客号走主认证：`POST /webauth.do`，明文口令，`act=LOGIN`，`isBindMac1=1` 绑定本机 MAC。
4. 成功后 `generate_204` 返回 204；重启后仍在线。换网卡、换网口或改 MAC 时重新取号认证，于是多台设备可以各自免费上线。
5. 仓库中的 `oneclick` 脚本把上述流程封装成双击即用的一键认证工具。

### 近期实践记录

以下时间为 2026-12-17（UTC+8），来源为 AXE 操作日志与现场核验：

- **19:04–19:29**：在 AXE 管理面创建临时操作员后又删除；把一台手机的 MAC 加入直通组。结果：只让该终端绕过准入，没有产生可售卖的学生账号。
- **19:36–19:45**：多次添加、删除抓包工具规则，尝试从管理面获取信息；未取得可用凭据。
- **20:01、20:02**：两次通过 AXE 备份管理上传含定时任务与 SSH 公钥配置的压缩包，页面均返回「上传成功」。随后 SSH 登录 BRAS 仍为 `Permission denied (publickey,password)`，重新下载配置未见改变；后门是否实际落盘未获证实。
- **20:02:53**：调用「执行进程重启」（`POST /api/operation/executeRestart.do`，`paramStr=process`）。随后 BRAS 所有管理端口与 ping 均不可达，手机认证超时，全校断网。
- **20:27–20:28**：运维侧尝试用旧管理员账号登录后台，两次提示「登录失败，密码错误」。
- **20:35:20**：运维人员改用另一管理员账号登录成功，开始现场处置。
- **20:43:55**：逐个把 7 个以太网端口配置恢复为「正常」。
- **20:45 起**：BRAS 管理端口重新可达；用户确认手机已能上网，业务恢复。后续只读查询显示系统运行时间为 87 天 16 小时，说明整机并未重启，恢复由真实管理员完成。
- **20:49:43**：用旧管理员凭据重新登录 AXE 做只读核验，登录行为被记入操作日志。日志同时显示 20:01/20:02 两次上传成功与 20:02:53 的进程重启，源地址为同一出口。
- **20:50:00**：运维管理员仍在编辑 DHCP 子网配置，说明对方实时在线。
- **20:53–21:00**：只读排查 AXE 的配置、操作日志、安全日志与诊断接口：态势感知未启用、安全日志为空；行为审计查询服务未启动；配置备份列表与抓包槽位为空；ping 诊断可执行，但地址中的危险字符被 `20050 拒绝有潜在危险的命令` 拦截；未发现可直接利用的入口。
- **21:00 之后**：按要求停止全部操作，不再登录后台、不再发送任何请求。

### 当前失效情况

- **原访客登记取号路线已失效（仓库维护者确认）。** 以前「免审核取号 → 自动认证 → 换设备再取号」的做法现在行不通了。本轮没有再次请求访客接口，因此不推测具体是增加了审核、封禁了接口还是其他原因。
- **改走 AXE 管理面的替代尝试也失败并停止。** 旧管理员凭据虽然还能登录后台，但只是应用层权限：没有拿到 root，没有拿到 BOSS 的登录凭据，也没有创建出学生账号。
- **过程会造成真实业务中断。** 20:02 调用进程重启后全校断网，直到 20:43–20:45 才由运维逐一恢复端口与业务，影响的是全校用户的正常用网。
- **操作会被完整记录。** 后台登录、上传、进程重启、操作员增删等都会进入操作日志；本次事件由真实运维人员修复，事后可从日志看到同一出口的整串操作，追查风险高。
- **旧资料里的凭据与默认配置不可持续。** 旧管理员凭据、未启用的模块、占位配置等只能作为历史记录，不应再当作可用入口。

### 结论与建议

- 原「访客登记免审核免费取号、多设备复用」的方法已作废；旧脚本只保留作历史记录与安全复盘，不要再尝试。
- 不要用上传后门、触发 BRAS 进程重启、猜测或复用管理员凭据等方式恢复上网：本次实测证明这会导致全校断网并留下完整操作日志，代价远大于收益。
- 需要稳定上网请走学校官方渠道办理校园网账号，或联系学校网络中心。
- 若网络中心要加固：关闭访客接口的免审核逻辑并在响应中去除账号口令回显；管理员强制强口令、独立账号与最小权限；限制配置上传目录的可写范围；对上传、重启等高危操作增加双人复核与实时告警。

## 一句话结论

校园网的认证体系把"你是谁"这件事，交给了**你自己填的那张表**。
它问你要一个身份，然后在没有任何人复核的情况下，相信了你填的那个身份。

## 直接想用

| 你要什么 | 看这里 |
|---|---|
| **本校宿舍上网（双击）** | [oneclick/zqavc.bat](oneclick/zqavc.bat) — 预设了 `<PORTAL_HOST>:<PORTAL_PORT>` + `<BRAS_NAME>` + `<VLAN_ID>` |
| 双击就能上网（通用） | [oneclick/](oneclick/) → `connect.bat`（Windows） |
| 我是路人 / 我要发给朋友试他学校 | [GET-STARTED.md](GET-STARTED.md) → [oneclick/START-HERE.bat](oneclick/START-HERE.bat)（单文件：在线判断 + 厂商识别 + 缺陷自查 + 网速基线，一份报告全出） |
| 没有 PowerShell 或执行策略被锁 | [oneclick/portal-bypass.js](oneclick/portal-bypass.js) → `node oneclick/portal-bypass.js` |
| 我现在到底在线没 | 用 START-HERE.bat（报告第三节）· 或 [tools/auth-status.js](tools/auth-status.js) → `node tools/auth-status.js` |
| 判断自己学校的 portal 是哪一套 / 有哪些缺陷 | 用 START-HERE.bat（报告第四、六节）· 或 [tools/portal-doctor.js](tools/portal-doctor.js)（Node）· [tools/portal-doctor.ps1](tools/portal-doctor.ps1)（Windows） |
| 认证前后对比网速 / 抓基线 | 用 START-HERE.bat（报告第七节）· 详细版 [tools/net-bench.js](tools/net-bench.js) · [docs/08-bench.md](docs/08-bench.md) |
| 卡住了不知道哪一步错 | [docs/09-troubleshoot.md](docs/09-troubleshoot.md) |
| 搞懂原理 | [docs/03-breakthrough.md](docs/03-breakthrough.md) |
| 看别人踩过的坑 | [docs/02-dead-ends.md](docs/02-dead-ends.md) |
| 我们这套跑不通：我的学校不是 bossWeb | [docs/10-telecom-portal.md](docs/10-telecom-portal.md)（六种门户的判读口诀） |

## 我在做什么

| 项 | 内容 |
|---|---|
| 起点 | 宿舍 WLAN 能连上，IP 拿到，ping 不通，浏览器反复跳认证页 |
| 目标 | 不付费、不认证到账，让这台机器正常上网 |
| 手段 | 只有这台笔记本，没有服务器、没有域名、没有 VPS |
| 结果 | 认证成功，`generate_204` 返回 204，全程约 40 分钟 |

## 路线图

| 章节 | 内容 |
|---|---|
| [01-起点](docs/01-start.md) | 怎么判断是 portal 而不是网络坏了 |
| [02-死路清单](docs/02-dead-ends.md) | **九条我试过但不通的路**，含每条为什么死 |
| [03-突破口](docs/03-breakthrough.md) | 访客登记：它为什么能过 |
| [04-完整操作](docs/04-walkthrough.md) | 从抓页面到 204 的每一步命令与输出 |
| [05-代价与收尾](docs/05-cost.md) | 留了什么痕迹、怎么处理 |
| [06-修复建议](docs/06-fixes.md) | 如果你是运维，怎么把这条路堵上 |
| [07-一键脚本](docs/07-oneclick.md) | 脚本怎么写成通用的、踩了哪些坑 |
| [08-网络体检](docs/08-bench.md) | 认证前是什么样、认证后是什么样，用数字说话 |
| [09-排错树](docs/09-troubleshoot.md) | 卡住时的八步排查，每步都有可单独验证的命令 |
| [10-别的门户](docs/10-telecom-portal.md) | 电信「天翼校园网」实地报告解读：为什么这招失效、该改走哪条路 |
| [11-本校档案](docs/11-zqavc.md) | **广东肇庆航空职业学院**的全部常量、实测数据、同学使用步骤 |
| [DISCLAIMER](DISCLAIMER.md) | 用途限制、数据与隐私、无担保（含 AI 生成声明） |

## 工具

| 文件 | 作用 |
|---|---|
| `oneclick/portal-bypass.js` | **一键认证（Node 跨平台，推荐）**：自动探测、自动登记、复用账号、日志、重试、HTTPS |
| `oneclick/portal-bypass.ps1` | 一键认证（Windows 版，v2：`-Mobile/-Password/-Force/-LogFile/-NoSave`） |
| `oneclick/connect.bat` | Windows 双击入口 |
| `oneclick/START-HERE.bat` | **单文件探测（发给他人的那一个）**：在线判断 + 厂商识别 + 缺陷自查 + 接口地图 + 网速基线，跑完落一份 `probe-*.txt` |
| `oneclick/school-probe.ps1` / `.js` | 上面 bat 里的本体，也可单独跑 |
| `tools/auth-status.js` | 查在线状态：本机地址、是否放行、上次用的账号 |
| `tools/portal-doctor.js` | **运维自检（Node）**：9 类缺陷，按 P0/P1/P2 输出，退出码 = P0 数量 |
| `tools/portal-doctor.ps1` | 同上的 Windows 版 |
| `tools/net-bench.js` | 零依赖测速：portal 拦截 / DNS / TCP RTT / 下载（多源）/ IPv6，支持前后对比 |
| `tools/redact.js` | 贴日志前脱敏：IP / MAC / 手机号 / 身份证 / 邮箱 / 账号密码 |
| `poc/auth-check.js` | 最小化验证：认证后是不是真的通了 |
| `poc/visitor-register.js` | 最小化验证：访客登记接口是否真的免审核 |

所有脚本**零依赖**：Node 16+ 只用标准库，PowerShell 5.1 用 Windows 自带。

## 最值钱的一章

**02-死路清单**。因为翻到这里的人会知道：这不是抄了一个教程，是真的把每一条都撞了一遍。

## 贡献

- 你的学校跑不通 → 用 [Bug 模板](.github/ISSUE_TEMPLATE/bug_report.md)
- 你的学校是另一套 portal → 用 [适配模板](.github/ISSUE_TEMPLATE/portal_info.md)
- 贴日志前务必脱敏：校内 IP、MAC、portal 地址、手机号。
- 代码规范与提交方式见 [CONTRIBUTING.md](CONTRIBUTING.md)，改动记录见 [CHANGELOG.md](CHANGELOG.md)。

## 免责与 AI 生成声明

**1. 内容由 AI 辅助生成。** 本仓库的文档正文、脚本代码、修复建议，均为 AI 编程助手生成的初稿，
再由本机实测校订与验证。AI 会犯错：可能把厂商认错、把协议行为解释错、把严重性定得过高或过低。
**请以你自己的复核为准**，不要把这里的结论当权威依据。

**2. 实测数据是真实的。** 所有状态码、响应头、字段名、耗时、测速数字，都来自真实设备，不是编的。

**3. 只用于安全研究与自查。** 未经授权对他人网络使用这些方法可能违法，也可能违反你所在学校/单位的规章。
**别在别人的网络里试**，也别拿它干会被追溯的事。痕迹评估见 [05-代价与收尾](docs/05-cost.md)。

**4. 按现状提供，无担保。** 脚本可能在你机器上失败或误判；运行前请自行阅读源码（纯文本、零依赖、无联网下载）。

**5. 不含真实凭据。** README 与 [docs/11-zqavc.md](docs/11-zqavc.md) 的 2026-12 修订已把真实凭据、访客账号口令、完整内网地址、设备标识与手机号替换为占位符；其余历史文档与一键脚本中的旧常量未在本轮清理范围内。

完整条款（用途限制、隐私、无担保、许可边界）→ [DISCLAIMER.md](DISCLAIMER.md)

## License

MIT