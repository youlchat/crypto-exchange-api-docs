![](https://www.okx.com/cdn/assets/imgs/595/23D78A1119864002BC04E68B58BC6CBC.png)

凡你所思，Agent 皆可为

对话即交易，用自然语言在欧易驱动交易，从发现行情到执行策略。

`$npxskills add okx/agent-skills`
**

[探索 Skills](/zh-hans/agent-tradekit/skills)
[查看文档](/docs-v5/agent_zh)
[](https://t.me/OKX_AgentKit)

OpenClaw

Claude 桌面版

Claude Code

Cursor

VS Code

1
打开 OpenClaw，将以下内容粘贴到对话框中 — 而非命令行

运行 npx skills add okx/agent-skills，解决遇到的问题，然后查看 BTC 价格。
**

2
添加您的欧易 API 凭证，打开终端并运行以下命令
创建 API
**

```
mkdir -p ~/.okx && cat > ~/.okx/config.toml << 'EOF' default_profile = "demo" [profiles.live]api_key    = "your-live-api-key"secret_key = "your-live-secret-key"passphrase = "your-live-passphrase" [profiles.demo]api_key    = "your-demo-api-key"secret_key = "your-demo-secret-key"passphrase = "your-demo-passphrase"demo       = trueEOF
```

**

3
开始 Agent 交易

查看我的欧易账户余额，以市价买入 500 USDT 的 BTC，止损设在 84,000
**

兼容所有 MCP 客户端

[](/docs-v5/agent_zh/#quick-start-openclaw)
[](/docs-v5/agent_zh/#quick-start-mcp-clients)
[](/docs-v5/agent_zh/#quick-start-mcp-clients)
[](/docs-v5/agent_zh/#quick-start-mcp-clients)
[](/docs-v5/agent_zh/#quick-start-mcp-clients)

## 两种交易方式

同一强大引擎，连接方式由您定。

### MCP 服务器

通过 Claude、ChatGPT 或任何支持 MCP 的 AI 对话交互。只需说出需求，AI 即可为您构建策略并执行交易。

#AI 原生
#Claude/GPT
#行情数据

[探索文档](/docs-v5/agent_zh/#mcp)

### CLI

直接在终端完成交易。将行情数据接入脚本、设置定时任务，在您自己的的开发环境中实现全方位内实现全自动化。

#终端
#Shell 管道
#定时任务

[探索文档](/docs-v5/agent_zh/#cli)

## 即插即用 Skills

按需定制您的工具。每个 Skill 都是独立模块，支持单一或组合安装，灵活搭配。

`$npxskills add okx/agent-skills`
**

`okx-cex-market`
### 行情数据

实时获取最新行情、盘口深度、K线走势、资金费率、持仓量及指数数据。无需 API Key 即可调用。

s#Public
s#Real-time
s#No Auth

`okx-cex-trade`
### 交易

支持现货、合约、期权及算法订单。轻松实现一键下单、撤单、改单及批量操作，更支持 OCO、移动止盈止损及网格策略。

s#Spot
s#Futures
s#Options
s#Algo

`okx-cex-portfolio`
### 资产组合

追踪账户余额、当前持仓、收益明细、账单历史、费率等级与资金划转。只需一个 Skill，全盘资产尽在掌握。

s#Balance
s#Positions
s#P&L
s#Fees

[前往 GitHub 探索全部 Skills](https://github.com/okx/agent-skills)

## 为全交易场景量身打造

涵盖网格、马丁格尔、算法订单、套利。只需一句话，您可以构建任意交易策略。

**
### 持仓健康检查

“查看我过去一周的盈亏和总手续费”

全面解析您的收益、手续费和风险敞口。让您瞬间对全盘资产了如指掌。

**
### 资讯驱动型交易

“突发新闻：SEC 批准了新的加密 ETF。立即市价买入 1,000 USD 的 BTC。”

极速响应市场异动。只需用日常语言下达指令，AI 即可在几秒内为您完成交易，告别繁琐的切屏操作。

**
### 现货买卖并设止盈/止损

“市价买入 500 USD 的 ETH。在 3,800 止盈，3,500 止损。”

一句话搞定现货下单与止盈止损。无需分别设置复杂的算法订单，单一意图，一次执行。

**
### 逢低定投

“我有 1,000 USD，每次 BTC 下跌 2% 就买入”

设定预算与抄底目标，AI 将自动分批挂单。无需盯盘，轻松完成资产积累。

**
### 网格交易策略

“设置一个 ETH/USD 网格，价格区间 $3,200 到 $3,800，共 10 格”

自动捕捉区间震荡收益。AI 为您计算网格间距、分配资金，并精准执行每一笔挂单。

**
### 订单批量管理

“撤销我所有 BTC/USD 的当前委托。”

一句话清空挂单。AI 会自动获取您的所有未成交订单并进行批量撤销。再也不用对着列表逐一点击。

## 常见问题

我可以用 Agent Trade Kit 做什么？

**

它几乎涵盖欧易的所有核心功能。您可以查询价格、交易现货、合约和期权，设置高级订单 (如止盈止损、移动止盈止损等)，管理账户，甚至运行网格策略。这一切都可以通过自然语言或命令行完成。完整功能列表请查看 GitHub。

如果 AI 犯错，我会损失资金吗？

**

我们内置了四层安全机制。您可通过 --demo 模式进行模拟交易，或使用 --read-only 模式限制 AI 仅查询数据。在实盘操作真实资金前，AI 也会受到严格限制。AI 可能会犯错。请在执行前独立核对所有订单信息，用户需自行承担交易带来的损失。

支持哪些 AI 客户端？

**

支持所有兼容 MCP (Model Context Protocol) 协议的 AI 客户端，包括 Claude Desktop、Claude Code、Cursor 以及各类 MCP SDK 自定义的 Agent。目前它在你的本地设备上运行，未来我们将推出云端 (Remote MCP) 部署支持。

使用 AI 交易时如何保障安全？

**

安全是双向的。您需要做好自己的部分，欧易也在为您保驾护航。   • 您需要怎么做：  1. 给 AI 单独开子账户，专 Key 专用，不混用  2. AI 账户只放给 AI 专用的钱，和主账户分开  3. 不要在对话里把 API Key 直接发给 AI  4. 交易权限设成“需要许可”，每一笔您说了才算  5. 第一次用可以先开模拟盘，跑通了再切实盘  6. 切勿向 Agent 透露敏感信息  7. 不要安装或启用非官方 Skills，以免造成资产损失   • 欧易为您做了什么：  1. 密钥只存您本地，AI 全程碰不到  2. 只读模式：AI 只能看，不能动  3. 模块权限控制：精确决定 AI 能用哪些功能  4. 实盘与模拟盘完全隔离，测试不会误动真实账户  5. 限速保护：异常指令自动拦截  6. 完全开源，每一行代码都可以自己审计

我的 API Key 安全吗？

**

是的，很安全。所有程序都在本地运行，但还是请您注意保护您的密钥安全，不要展示给 AI 客户端。您的密钥仅保存在本地配置文件 (~/.okx/config.toml) 中，签名过程完全在本地完成，AI 无法获取您的敏感凭证。除欧易官方服务器外，没有任何数据会被发送到第三方。代码完全开源，欢迎在 GitHub 上随时查看。另外您需要对自己的 API Key 的安全负责。

我能用 Agent Trade Kit 交易合约或期权等产品吗？

**

可以，但这完全取决于您的欧易账户权限。  Agent Trade Kit 只能执行您在欧易平台上已被授权的操作，它无法绕过规则或修改您的交易权限。如果您的账户本身支持交易交割、永续合约或期权，AI 就可以帮您执行。  相反，如果您的所在地区或账户类型受到限制 (例如无法交易衍生品)，这些高级交易工具对您将不可用。  可以把它当成一个遥控器：它只能控制电视本身支持的功能，无法播放您没订阅的频道。如果您不确定自己的账户权限，请随时查看您的欧易账户设置。

使用 Agent Trade Kit 有哪些风险？

**

Agent Trade Kit 是一个用于辅助 AI 自动化交易的工具包，不构成任何财务、投资、法律或税务建议。在使用前，请务必了解以下风险与责任：  • AI 与市场风险： AI 模型可能会犯错、产生幻觉或基于过时信息行动。结合加密市场的剧烈波动、滑点、流动性限制或系统延迟，自动化操作可能导致重大资金损失。  • 第三方模型风险： 该工具包依赖于第三方大语言模型 (LLM)。欧易无法控制、验证或背书这些模型，也不对其输出结果负责。本工具包按“原样”及“现有”状态提供，不作任何执行可靠性或可用性保证。  • 用户全责： 您需对自己的交易行为负全责。请务必：独立核实所有 AI 生成的信息、持续监控自动化策略，并妥善保管您的 API 凭证。强烈建议您遵循“最小权限”原则 (除非绝对必要，切勿开启提币权限)、绑定受信任的 IP，并在实盘放大资金前进行小额测试。  • 免责与赔偿： 在法律允许的最大范围内，欧易对因使用本工具包或依赖 AI 输出而导致的任何直接或间接损失不承担法律责任。您同意赔偿并使欧易免受因您的使用行为或交易活动引发的任何索赔。