# Crypto Exchange API Documentation

<p align="center">
  <img src="https://img.shields.io/badge/Exchanges-5-brightgreen" alt="Exchanges">
  <img src="https://img.shields.io/badge/Documents-1615-blue" alt="Documents">
  <img src="https://img.shields.io/badge/Size-21MB-success" alt="Size">
  <img src="https://img.shields.io/badge/License-MIT-yellow" alt="License">
</p>

<p align="center">
  🚀 五大主流加密货币交易所API文档集合 | AI友好格式 | 持续更新
</p>

---

## 📋 项目简介

本项目收集并整理了全球五大主流加密货币交易所的官方API文档，已将原始HTML格式转换为Markdown格式，便于：

- 🤖 **AI/大模型读取**：纯文本格式，更易解析和理解
- 🔍 **全文搜索**：快速检索所需API信息
- 📝 **文档管理**：清晰的目录结构，方便维护
- 💻 **开发者参考**：代码示例与API参数一目了然

---

## 📊 文档统计

| 交易所 | 文档数量 | 覆盖范围 | 数据大小 |
|--------|----------|----------|----------|
| **Binance** (现货) | 168 | REST API, WebSocket, 现货交易 | ~4MB |
| **Binance** (衍生品) | 561 | 期货, 期权, 杠杆代币 | ~3MB |
| **Bitget** | 368 | 现货, 合约, 跟单交易 | ~5MB |
| **Bybit** | 375 | 统一账户, 期权, 现货 | ~4MB |
| **OKX** | 143 | 合约, 现货, 期权, DeFi | ~5MB |
| **总计** | **1,615** | **全市场覆盖** | **~21MB** |

---

## 📁 项目结构

```
crypto-exchange-api-docs/
├── docs/
│   ├── binance-spot/           # Binance 现货API文档
│   │   ├── rest-api/          # REST API接口
│   │   ├── websocket-api/     # WebSocket接口
│   │   └── ...
│   ├── binance-derivatives/    # Binance 衍生品API文档
│   │   ├── usds-margined-futures/  # USDT合约
│   │   ├── coin-margined-futures/   # 币本位合约
│   │   └── ...
│   ├── bitget/                # Bitget API文档
│   │   ├── spot/              # 现货API
│   │   ├── contract/          # 合约API
│   │   └── ...
│   ├── bybit/                 # Bybit API文档
│   │   ├── v5/               # V5 API
│   │   └── ...
│   └── okx/                   # OKX API文档
│       ├── trade/             # 交易API
│       ├── market/            # 市场数据API
│       └── ...
├── README.md                   # 项目说明文档
├── LICENSE                    # MIT许可证
├── CONTRIBUTING.md            # 贡献指南
└── .gitignore                # Git忽略规则
```

---

## 🎯 文档内容

### Binance (币安)

**现货API** (`binance-spot/`)
- ✅ 现货交易API
- ✅ 账户管理API
- ✅ 行情数据API
- ✅ WebSocket推送API
- ✅ 杠杆交易API
- ✅ 质押API

**衍生品API** (`binance-derivatives/`)
- ✅ USDT永续合约
- ✅ 币本位永续合约
- ✅ 交割合约
- ✅ 期权交易
- ✅ 统一账户API

### Bitget

- ✅ 现货API
- ✅ 合约API (USDT/币本位)
- ✅ 跟单交易API
- ✅ 杠杆API
- ✅ 网格交易API
- ✅ WebSocket接口

### Bybit

- ✅ 统一账户API (V5)
- ✅ 现货交易API
- ✅ 合约交易API
- ✅ 期权交易API
- ✅ 市场数据API
- ✅ 资产管理API

### OKX

- ✅ 交易API (现货/合约)
- ✅ 市场数据API
- ✅ 账户API
- ✅ 杠杆/保证金API
- ✅ 期权API
- ✅ WebSocket接口
- ✅ ETP/指数API

---

## 🔍 文档格式

每个API文档包含以下内容：

```markdown
# API接口名称

## 接口描述
简要说明接口功能

## HTTP请求
- 方法: GET/POST
- 端点: /api/v3/...

## 请求参数
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| symbol | STRING | YES | 交易对 |

## 请求示例
```python
import requests

url = "https://api.binance.com/api/v3/order"
params = {...}
response = requests.post(url, params=params)
```

## 响应参数
| 参数名 | 类型 | 说明 |
|--------|------|------|
| orderId | LONG | 订单ID |

## 响应示例
```json
{
  "orderId": 123456,
  "status": "NEW"
}
```

## 错误码
| 错误码 | 说明 |
|--------|------|
| -1000 | 系统错误 |
```

---

## 🚀 快速开始

### 1. 查看特定交易所文档

```bash
# 查看Binance现货文档
ls docs/binance-spot/

# 查看OKX交易API
ls docs/okx/
```

### 2. 搜索特定API

```bash
# 使用grep搜索
grep -r "GET /api/v3/order" docs/

# 或使用find
find docs -name "*.md" | xargs grep "kline"
```

### 3. 在代码中使用

```python
# 直接读取文档
with open('docs/binance-spot/rest-api_order.md', 'r') as f:
    api_doc = f.read()
    # 传递给AI模型分析
```

---

## 📦 如何获取

### 方法一：Clone整个仓库

```bash
git clone https://github.com/yourusername/crypto-exchange-api-docs.git
cd crypto-exchange-api-docs
```

### 方法二：下载单个交易所文档

```bash
# 只下载Binance现货文档
wget https://github.com/yourusername/crypto-exchange-api-docs/raw/main/docs/binance-spot.zip
```

### 方法三：API调用

```python
import requests

# 获取文档列表
response = requests.get('https://api.github.com/repos/yourusername/crypto-exchange-api-docs/contents/docs')
files = response.json()
```

---

## 🤝 贡献指南

欢迎提交Issue和Pull Request！

### 贡献流程

1. **Fork** 本仓库
2. **Clone** 您的Fork: `git clone https://github.com/YOUR_USERNAME/crypto-exchange-api-docs.git`
3. **创建分支**: `git checkout -b feature/amazing-api`
4. **提交更改**: `git commit -m 'Add amazing API documentation'`
5. **推送分支**: `git push origin feature/amazing-api`
6. **创建Pull Request**

### 更新文档

如果您发现文档过时或有错误：

1. 在Issue中描述问题
2. 或者直接提交PR修正
3. 提供官方文档链接作为参考

---

## 📅 更新日志

### v1.0.0 (2026-04-21)
- ✨ 初始版本发布
- ✅ 支持5大交易所API文档
- ✅ HTML转Markdown格式优化
- ✅ 完整的目录结构
- ✅ 1615个API文档页面

### 即将更新
- 🔄 自动同步官方最新文档
- 🔄 增加更多示例代码
- 🔄 添加中文版文档
- 🔄 开发文档搜索工具

---

## ⚠️ 免责声明

本项目仅用于教育和参考目的：

- 📚 文档来源于各交易所官方公开API文档
- ⚠️ 不对文档的实时性负责
- 🔒 请勿将本项目用于非法交易或操纵市场
- 💡 使用前请以官方文档为准

**重要提示**：加密货币交易存在风险，请谨慎操作！

---

## 📞 联系与支持

- 🐛 发现Bug？请提交 [Issue](https://github.com/yourusername/crypto-exchange-api-docs/issues)
- 💡 有好建议？请提交 [Feature Request](https://github.com/yourusername/crypto-exchange-api-docs/issues)
- 📧 商务合作：contact@example.com

---

## 📜 许可证

本项目采用 [MIT License](LICENSE) 开源许可证。

---

## ⭐ 支持项目

如果这个项目对您有帮助，请给我一个Star！

```bash
git clone https://github.com/yourusername/crypto-exchange-api-docs.git
cd crypto-exchange-api-docs
git star
```

或者在GitHub页面点击 ⭐ 按钮

---

<p align="center">
  Made with ❤️ for the crypto community
</p>

<p align="center">
  © 2026 Crypto Exchange API Docs. All rights reserved.
</p>
