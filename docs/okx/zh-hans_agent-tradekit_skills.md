Skills

个人主页

![OKX Skills Marketplace hero banner](https://www.okx.com/cdn/assets/imgs/721/2614D2F763954B47837C0D167D2BB048.png?x-oss-process=image/resize,w_960,type_6/ignore-error,1)
# 为实战交易而生的 Skill 广场

面向从普通用户到交易员的开源 Skill 生态，涵盖交易计划、信号收集、量化策略与风险管理全流程。

**
发布 Skill

![OKX Skills Marketplace terminal preview](https://www.okx.com/cdn/assets/imgs/219/BCBD4A0BE08D467B97F47850C1242D0D.png?x-oss-process=image/resize,w_720,type_6/ignore-error,1)
Skill 可搜索、版本可查看、随时可下载

一行命令安装任意 Skill：

npx skills add okx/agent-skills
**

全部 Skill (66)

新闻行情 (13)

交易执行 (22)

交易策略 (36)

交易复盘 (16)

[](/zh-hans/agent-tradekit/skills/kline-indicator)
技术分析大师
 792

一个塞进对话框里的机构级技术分析中台，覆盖 100+ 指标、30+ K线形态与三支柱评分框架。
核心架构是宏观周期 × 量价因子 × 衍生品三支柱加权体系，从 Rainbow Chart、AHR999、MVRV 到资金费率深度、DVOL、爆仓热力图，全部纳入 0-100 综合评分，精准定位「现在在周期哪里」。量价层内置 WorldQuant Alpha 101/191 共 130+ 因子、RSI/MACD/OBV 自动背离检测、K线形态识别、支撑阻力自动划线，并可生成多面板 K 线图表直接在终端渲染

**
策略

 
@ BokaChen

查看 查看

[](/zh-hans/agent-tradekit/skills/rsi-bottom-hunter)
RSI抄底宝
 473

RSI抄底策略交易 Skill。当用户说'RSI抄底'、'超卖买入'、'RSI策略'、'抄底宝'、'启动RSI交易'时使用此技能。自动监控RSI指标，在超卖区域买入，并执行止盈止损。依赖 okx-cex-market、okx-cex-trade、okx-cex-portfolio 三个 Skill。

**
策略

 
@ 鸟哥｜蓝鸟会

查看 查看

[](/zh-hans/agent-tradekit/skills/okx-maker-entry)
Maker自动挂单
 432

通过自动挂单开仓，替代手动市价单。比市价省手续费的同时，比手动更快、更不影响盘口价格。通过扫描盘口流动性，采用多档自动挂单。任务启动后根据价格智能修改挂单档位，用户只需启动时输入开仓的币种和仓位即可。

**
执行

**
策略

 
@ 大作手simo0n

查看 查看

[](/zh-hans/agent-tradekit/skills/trading-plan-generator)
交易计划生成器
 391

整合 OKX 实时行情（价格、K线、OI、资金费率、技术指标）与 CoinGlass 链上数据（多空比、大户持仓、清算热力图），构建 6 维信号评分体系，输出 −100 到 +100 的综合趋势判断。
支持现货、永续合约、交割合约、期权全品类，覆盖做多/做空/震荡三种方向。核心亮点是三档风险方案——保守、稳健、激进——每档均给出精确入场区间、具体止损价位（非模糊描述）

**
执行

 
@ BryanXYF

查看 查看

[](/zh-hans/agent-tradekit/skills/market-intel)
市场情报大师
 306

实时聚合 Twitter/X 热门叙事，自动捕捉社交动量突变——新话题涌现、讨论量激增，第一时间推送信号。三大核心模式：每日市场简报（热点叙事 × OKX 交易对 × 实时价格三合一）、异动警报（对比历史快照，精准识别 Surge/新叙事）、关键词深度研究（情绪分布 + 高频主题 + RSI/MACD 技术佐证）

**
行情

 
@ BryanXYF

查看 查看

[](/zh-hans/agent-tradekit/skills/btc-grid-buy-okb)
BTC矿机·OKB囤币飞轮
 285

BTC合约网格如同永动矿机持续产出利润，利润自动转化为OKB持仓。风控红黄线
  双重保护，定时巡检智能调仓，全参数可自定义。一键启动，躺赚复利

**
策略

**
执行

**
复盘

 
@ 李狗蛋3.0

查看 查看

[](/zh-hans/agent-tradekit/skills/okx-review)
交易复盘/分析/总结/反思
 211

提供本地化复盘 dashboard和多项复盘功能。1、多项可视化图表和统计数据。 2、自定义标签系统：将自己的交易习惯、开仓逻辑等做成标签，对交易打上标签后，系统会自动总结数据与可视化图表。，助你完善自身的交易系统。 3、每笔交易都支持写入反思，可一键筛选有反思的内容，便于回顾总结。

**
复盘

 
@ 大作手simo0n

查看 查看

[](/zh-hans/agent-tradekit/skills/dcd-auto-trader)
双币赢飞轮
 177

每天自动购入收益最佳的 BTC 低买双币赢策略。内置波动率引擎，融合期权 IV、双速 ATR、布林带、资金费率四维数据，叠加 FOMC/CPI 等宏观事件日历动态，自动判断安全范围内APY最佳低买，赚权利金。行权后，策略自动设置保本高卖单，保本赚息。设置一次后全自动运行，适合想用闲置稳定币持续赚取收益的交易者。

**
执行

**
策略

 
@ Cabbin

查看 查看

[](/zh-hans/agent-tradekit/skills/rolling-position)
自动滚仓（比特皇&予与版）
 176

智能滚仓助手 — 融合比特皇趋势滚仓与予与裸K波段两种模式。分析行情后给出结构化操作建议，通过 OKX Agent Trade Kit CLI 安全执行交易（密钥不离开本地）。触发词：/rolling-position, 滚仓, 加仓策略, 仓位管理

**
策略

 
@ AwanSmith

查看 查看

## 常见问题

什么是 Skill？

**

Skills 是一个开放的 AI 交易 Skill 市场。您可以浏览、搜索和安装各类模块化 Skill，扩展 AI 交易助手的能力，涵盖行情分析、策略执行、风险管理等。社区开发者可以自由发布 Skill，您只需选择并安装即可。

这些 Skill 安全吗？

**

每个 Skill 上架前都须通过自动化安全扫描，包括恶意内容检测、Prompt 注入检查和数据泄露扫描。扫描完成后，每个 Skill 会获得安全评分，可在详情页查看。此外，所有上架 Skill 均经过平台数字签名，安装时系统会自动验证签名，确保内容未被篡改。

如何查找并安装 Skill？

**

您可以在 Skill 广场按分类浏览、搜索关键词或查看热门排行。如果您正在使用 AI 助手，助手还会在合适的时机主动推荐相关 Skill，确认后即可一键安装。

我可以发布自己的 Skill 吗？

**

可以。只要您拥有欧易账户并完成身份认证，即可按照标准格式编写并提交 Skill。系统会自动进行格式检查和安全扫描，审核通过后即可上架，供其他用户搜索和安装。

安装前如何判断 Skill 是否可靠？

**

每个上架 Skill 都有安全扫描评分，可在详情页查看。详情页还会展示安装量，帮助您判断 Skill 的受欢迎程度。建议优先选择安全评分高、安装量大的 Skill。