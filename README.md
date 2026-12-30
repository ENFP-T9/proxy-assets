# proxy-assets

公开的**策略组图标与脚本库**，供 Surge / Stash / OpenClash / Clash Verge 等通过 raw 链接直接引用。

- 图标：`icons/<Name>.png`，共 25 个。
- 脚本：`scripts/surge/home-panel.js`，Surge 家庭服务可达性面板。
- 本仓库**不含**任何订阅链接、密码、密钥或内网地址。

![预览](docs/preview.png)

`docs/preview.png` 是用本仓库图标拼贴出来的总览图。

## 引用方式

```
https://raw.githubusercontent.com/ENFP-T9/proxy-assets/main/icons/<Name>.png
https://raw.githubusercontent.com/ENFP-T9/proxy-assets/main/scripts/surge/home-panel.js
```

`<Name>` 区分大小写，必须与下表文件名完全一致。

### Surge

```ini
[Proxy Group]
🇯🇵 Japan = select, ..., icon-url=https://raw.githubusercontent.com/ENFP-T9/proxy-assets/main/icons/Japan.png
```

### Stash / Clash Verge / OpenClash（Clash 系 YAML）

```yaml
proxy-groups:
  - name: 🤖 Claude
    type: select
    icon: https://raw.githubusercontent.com/ENFP-T9/proxy-assets/main/icons/Claude.png
    proxies: [...]
```

## 图标清单

共 25 个。

| 预览 | 文件 | 用途（对应策略组） | 来源 |
| --- | --- | --- | --- |
| <img src="icons/Amy.png" width="32" alt="Amy"> | `Amy.png` | 机场订阅组 | [Orz-3/mini](https://raw.githubusercontent.com/Orz-3/mini/master/Color/Amy.png) |
| <img src="icons/Apple.png" width="32" alt="Apple"> | `Apple.png` | Apple 服务 | [Koolson/Qure](https://raw.githubusercontent.com/Koolson/Qure/master/IconSet/Color/Apple.png) |
| <img src="icons/AppleTV.png" width="32" alt="AppleTV"> | `AppleTV.png` | Apple TV | [Orz-3/mini](https://raw.githubusercontent.com/Orz-3/mini/master/Color/AppleTV.png) |
| <img src="icons/ChatGPT.png" width="32" alt="ChatGPT"> | `ChatGPT.png` | ChatGPT / OpenAI | [Koolson/Qure](https://raw.githubusercontent.com/Koolson/Qure/master/IconSet/Color/ChatGPT.png) |
| <img src="icons/China.png" width="32" alt="China"> | `China.png` | 中国大陆 / 直连 | [Koolson/Qure](https://raw.githubusercontent.com/Koolson/Qure/master/IconSet/Color/China.png) |
| <img src="icons/Claude.png" width="32" alt="Claude"> | `Claude.png` | Claude | [Claude 品牌样例](https://platform.claude.com/docs/en/manage-claude/oauth-apps/branding-samples) |
| <img src="icons/FallBack.png" width="32" alt="FallBack"> | `FallBack.png` | 故障转移 / 回退 | [fmz200/wool_scripts](https://raw.githubusercontent.com/fmz200/wool_scripts/main/icons/apps/FallBack.png) |
| <img src="icons/Final.png" width="32" alt="Final"> | `Final.png` | 兜底规则（FINAL / MATCH） | [Koolson/Qure](https://raw.githubusercontent.com/Koolson/Qure/master/IconSet/Color/Final.png) |
| <img src="icons/Global.png" width="32" alt="Global"> | `Global.png` | 全球 / 国外流量 | [Koolson/Qure](https://raw.githubusercontent.com/Koolson/Qure/master/IconSet/Color/Area.png)（原文件名 `Area.png`） |
| <img src="icons/GrokBot-Gray.png" width="32" alt="GrokBot-Gray"> | `GrokBot-Gray.png` | Grok（`GrokBot.png` 的灰色变体） | [lobehub/lobe-icons](https://raw.githubusercontent.com/lobehub/lobe-icons/master/packages/static-png/light/grokbot.png) 的 `grokbot.png`，透明底、`#8E8E93` 灰色版本（[处理链接](https://wsrv.nl/?url=raw.githubusercontent.com/lobehub/lobe-icons/master/packages/static-png/light/grokbot.png&w=256&h=256&fit=contain&we&cbg=00000000&filt=duotone&start=8E8E93&stop=8E8E93&output=png)） |
| <img src="icons/GrokBot.png" width="32" alt="GrokBot"> | `GrokBot.png` | Grok | [lobehub/lobe-icons](https://raw.githubusercontent.com/lobehub/lobe-icons/master/packages/static-png/light/grokbot.png) 的 `grokbot.png`，白底圆形版本（[处理链接](https://wsrv.nl/?url=raw.githubusercontent.com/lobehub/lobe-icons/master/packages/static-png/light/grokbot.png&w=256&h=256&fit=contain&cbg=white&bg=white&mask=circle&output=png)） |
| <img src="icons/Hong_Kong.png" width="32" alt="Hong_Kong"> | `Hong_Kong.png` | 香港节点 | [Koolson/Qure](https://raw.githubusercontent.com/Koolson/Qure/master/IconSet/Color/Hong_Kong.png) |
| <img src="icons/Japan.png" width="32" alt="Japan"> | `Japan.png` | 日本节点 | [Koolson/Qure](https://raw.githubusercontent.com/Koolson/Qure/master/IconSet/Color/Japan.png) |
| <img src="icons/Muse.png" width="32" alt="Muse"> | `Muse.png` | Muse | [lobehub/lobe-icons](https://raw.githubusercontent.com/lobehub/lobe-icons/master/packages/static-png/light/muse-color.png) 的 `muse-color.png`，裁掉空白后等比缩放、居中放进 256×256 透明底 |
| <img src="icons/PikPak.png" width="32" alt="PikPak"> | `PikPak.png` | PikPak | [fmz200/wool_scripts](https://raw.githubusercontent.com/fmz200/wool_scripts/main/icons/apps/PikPak.png) |
| <img src="icons/PlayStation.png" width="32" alt="PlayStation"> | `PlayStation.png` | PlayStation | [Koolson/Qure](https://raw.githubusercontent.com/Koolson/Qure/master/IconSet/Color/PlayStation.png) |
| <img src="icons/Proxy.png" width="32" alt="Proxy"> | `Proxy.png` | 主代理 / 节点选择 | [Koolson/Qure](https://raw.githubusercontent.com/Koolson/Qure/master/IconSet/Color/Proxy.png) |
| <img src="icons/Singapore.png" width="32" alt="Singapore"> | `Singapore.png` | 新加坡节点 | [Koolson/Qure](https://raw.githubusercontent.com/Koolson/Qure/master/IconSet/Color/Singapore.png) |
| <img src="icons/Speedtest.png" width="32" alt="Speedtest"> | `Speedtest.png` | Speedtest 测速 | [homarr-labs/dashboard-icons](https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/ookla-speedtest.png)（原文件名 `ookla-speedtest.png`） |
| <img src="icons/Spotify.png" width="32" alt="Spotify"> | `Spotify.png` | Spotify | [homarr-labs/dashboard-icons](https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/spotify.png) |
| <img src="icons/Tailscale.png" width="32" alt="Tailscale"> | `Tailscale.png` | Tailscale | [tailscale/tailscale](https://raw.githubusercontent.com/tailscale/tailscale/main/client/systray/tailscale.png) |
| <img src="icons/Telegram.png" width="32" alt="Telegram"> | `Telegram.png` | Telegram | [Koolson/Qure](https://raw.githubusercontent.com/Koolson/Qure/master/IconSet/Color/Telegram.png) |
| <img src="icons/Ubisoft.png" width="32" alt="Ubisoft"> | `Ubisoft.png` | Ubisoft | [simple-icons](https://cdn.simpleicons.org/ubisoft/000000) 转成 256×256 PNG（[处理链接](https://wsrv.nl/?url=cdn.simpleicons.org/ubisoft/000000&w=256&h=256&fit=contain&output=png)） |
| <img src="icons/United_States.png" width="32" alt="United_States"> | `United_States.png` | 美国节点 | [Koolson/Qure](https://raw.githubusercontent.com/Koolson/Qure/master/IconSet/Color/United_States.png) |
| <img src="icons/X.png" width="32" alt="X"> | `X.png` | X / Twitter 相关组 | [Koolson/Qure](https://raw.githubusercontent.com/Koolson/Qure/master/IconSet/Color/X.png) |

### 图标尺寸

图标尺寸并不统一：

- 多数为 144×144；
- 256×256：`Claude.png`、`GrokBot.png`、`GrokBot-Gray.png`、`Muse.png`、`Ubisoft.png`；
- 512×512：`Speedtest.png`、`Spotify.png`、`Tailscale.png`；
- 108×108：`Amy.png`、`AppleTV.png`、`PikPak.png`。

Surge / Clash 系客户端会自行缩放显示，一般无需在意。

### 添加新图标

放入 `icons/` 后，须在上表中补上预览、文件名、用途、来源。

## Surge 家庭面板脚本

`scripts/surge/home-panel.js` 是一个 Surge 通用面板（generic panel）脚本：经指定策略组去请求一组 URL，在面板中显示每个目标是否可达、耗时，并汇总在线数量。

- 参数格式：`policy=策略组名&targets=名称|URL;名称|URL;...`
  - `policy`：用于发出探测请求的策略组，缺省为 `🏠 Home`；面板标题会显示该组当前选中的节点。
  - `targets`：用 `;` 分隔多个目标，每个目标为 `名称|URL`。
- 判定：HTTP 状态码 `< 500` 视为可达（401/403 也说明服务在线）；网络失败或 `>= 500` 视为不可达。
- 单个请求超时为 5 秒（写在脚本内）；所有目标并发探测，全部返回后输出结果。建议 `[Script]` 的 `timeout` 设为 20。
- **脚本本身不含任何内网地址、主机名或密钥**；真实 targets 只写在你自己 Surge 配置的 `argument` 里。

引用示例（`192.0.2.10` 是文档保留地址，仅作占位）：

```ini
[Script]
home-panel = type=generic,timeout=20,script-path=https://raw.githubusercontent.com/ENFP-T9/proxy-assets/main/scripts/surge/home-panel.js,argument=policy=🏠 Home&targets=Example|http://192.0.2.10:80/

[Panel]
home-panel = script-name=home-panel,update-interval=600
```

## 来源与版权

本仓库中的图标版权归各自所有者。本仓库只保存副本，方便通过 raw 链接引用，**不声称拥有这些图标的版权**，也不授予第三方 Logo 或商标的任何权利。各文件的具体出处见上表「来源」列。

上游项目与页面：

- https://github.com/Koolson/Qure
- https://github.com/Orz-3/mini
- https://github.com/fmz200/wool_scripts
- https://github.com/lobehub/lobe-icons
- https://github.com/homarr-labs/dashboard-icons
- https://github.com/simple-icons/simple-icons
- https://github.com/tailscale/tailscale
- Claude 品牌样例：https://platform.claude.com/docs/en/manage-claude/oauth-apps/branding-samples

脚本与文档以 MIT 许可发布；图标的说明见 [LICENSE](LICENSE)。MIT 许可只覆盖脚本和文档，并不授予图标所涉第三方 Logo 或商标的任何权利。部分图标最初来自公开图标集，仅用于个人策略组标注；品牌 / 服务类图标**不是官方 Logo**，本仓库与相关公司无任何关联，也**未声称获得官方授权或商标许可**；相关商标归各自权利人所有。
