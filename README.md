# proxy-assets

公开的**策略组图标与脚本库**，供 Surge / Stash / OpenClash / Clash Verge 等通过 raw 链接直接引用。

- 图标：`icons/<Name>.png`，共 24 个。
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

共 24 个。

| 文件 | 用途（对应策略组） |
| --- | --- |
| `Amy.png` | 机场订阅组 |
| `Apple.png` | Apple 服务 |
| `AppleTV.png` | Apple TV |
| `ChatGPT.png` | ChatGPT / OpenAI |
| `China.png` | 中国大陆 / 直连，**以及台湾组**（见下） |
| `Claude.png` | Claude |
| `FallBack.png` | 故障转移 / 回退 |
| `Final.png` | 兜底规则（FINAL / MATCH） |
| `Global.png` | 全球 / 国外流量 |
| `GrokBot-Gray.png` | Grok（`GrokBot.png` 的灰色变体） |
| `GrokBot.png` | Grok |
| `Hong_Kong.png` | 香港节点 |
| `Japan.png` | 日本节点 |
| `PikPak.png` | PikPak |
| `PlayStation.png` | PlayStation |
| `Proxy.png` | 主代理 / 节点选择 |
| `Singapore.png` | 新加坡节点 |
| `Speedtest.png` | Speedtest 测速 |
| `Spotify.png` | Spotify |
| `Tailscale.png` | Tailscale |
| `Telegram.png` | Telegram |
| `Ubisoft.png` | Ubisoft |
| `United_States.png` | 美国节点 |
| `X.png` | X / Twitter 相关组 |

### 图标尺寸

图标尺寸并不统一：

- 多数为 144×144；
- 256×256：`Claude.png`、`GrokBot.png`、`GrokBot-Gray.png`、`Ubisoft.png`；
- 512×512：`Speedtest.png`、`Spotify.png`、`Tailscale.png`；
- 108×108：`Amy.png`、`AppleTV.png`、`PikPak.png`。

Surge / Clash 系客户端会自行缩放显示，一般无需在意。

### 台湾策略组

按使用者要求，**台湾策略组继续使用 `China.png`（中国国旗）**。本仓库不另做台湾旗图标；配置里台湾组的图标链接写 `.../icons/China.png` 即可。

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

## 许可

- 脚本与文档以 MIT 许可发布；图标的说明见 [LICENSE](LICENSE)。
- 部分图标最初来自公开图标集，仅用于个人策略组标注。
- 品牌 / 服务类图标**不是官方 Logo**，本仓库与相关公司无任何关联，也**未声称获得官方授权或商标许可**；相关商标归各自权利人所有。
