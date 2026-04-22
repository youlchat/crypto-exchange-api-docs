# 加密货币交易所API文档 / Crypto Exchange API Documentation

<p align="center">
  <img src="https://img.shields.io/badge/Exchanges-5-brightgreen" alt="Exchanges">
  <img src="https://img.shields.io/badge/Documents-1615-blue" alt="Documents">
  <img src="https://img.shields.io/badge/Size-21MB-success" alt="Size">
  <img src="https://img.shields.io/badge/License-MIT-yellow" alt="License">
</p>

<p align="center">
  🚀 五大主流加密货币交易所API文档集合 | AI友好格式 | 持续更新
  <br>
  <br>
  🚀 Complete Collection of 5 Major Cryptocurrency Exchange API Documentation | AI-Friendly Format | Regularly Updated
</p>

---

## 📋 项目简介 / Project Overview

### 中文版本

本项目收集并整理了全球五大主流加密货币交易所的官方API文档，已将原始HTML格式转换为Markdown格式，便于：

- 🤖 **AI/大模型读取**：纯文本格式，更易解析和理解
- 🔍 **全文搜索**：快速检索所需API信息
- 📝 **文档管理**：清晰的目录结构，方便维护
- 💻 **开发者参考**：代码示例与API参数一目了然

### English Version

This project collects and organizes official API documentation from the world's top 5 cryptocurrency exchanges. All HTML files have been converted to Markdown format for:

- 🤖 **AI/LLM Processing**: Plain text format, easier to parse and understand
- 🔍 **Full-text Search**: Quickly search for needed API information
- 📝 **Document Management**: Clear directory structure, easy to maintain
- 💻 **Developer Reference**: Code examples and API parameters at a glance

---

## 📊 文档统计 / Documentation Statistics

| 交易所 / Exchange | 文档数量 / Docs | 覆盖范围 / Coverage | 数据大小 / Size |
|-------------------|----------------|--------------------|----------------|
| **Binance** (现货/Spot) | 168 | REST API, WebSocket, 现货交易/Spot Trading | ~4MB |
| **Binance** (衍生品/Derivatives) | 561 | 期货/Futures, 期权/Options, 杠杆代币/Leveraged Tokens | ~3MB |
| **Bitget** | 368 | 现货/Spot, 合约/Contracts, 跟单交易/Copy Trading | ~5MB |
| **Bybit** | 375 | 统一账户/Unified Account, 期权/Options, 现货/Spot | ~4MB |
| **OKX** | 143 | 合约/Contracts, 现货/Spot, 期权/Options, DeFi | ~5MB |
| **总计/Total** | **1,615** | **全市场覆盖/Full Market Coverage** | **~21MB** |

---

## 📁 项目结构 / Project Structure

```
crypto-exchange-api-docs/
├── docs/
│   ├── binance-spot/           # Binance 现货API文档 / Binance Spot API Docs
│   ├── binance-derivatives/    # Binance 衍生品API文档 / Binance Derivatives API Docs
│   ├── bitget/                 # Bitget API文档 / Bitget API Docs
│   ├── bybit/                 # Bybit API文档 / Bybit API Docs
│   └── okx/                   # OKX API文档 / OKX API Docs
├── README.md                   # 项目说明文档 / Project Documentation
├── LICENSE                    # MIT许可证 / MIT License
├── CONTRIBUTING.md            # 贡献指南 / Contribution Guidelines
├── UBUNTU_UPLOAD_GUIDE.md     # Ubuntu上传指南 / Ubuntu Upload Guide
├── UPLOAD_GUIDE.md           # 通用上传指南 / General Upload Guide
└── .gitignore                # Git忽略规则 / Git Ignore Rules
```

---

## 🎯 文档内容 / Documentation Content

### Binance (币安)

**现货API / Spot API** (`binance-spot/`)
- ✅ 现货交易API / Spot Trading API
- ✅ 账户管理API / Account Management API
- ✅ 行情数据API / Market Data API
- ✅ WebSocket推送API / WebSocket Stream API
- ✅ 杠杆交易API / Margin Trading API
- ✅ 质押API / Staking API

**衍生品API / Derivatives API** (`binance-derivatives/`)
- ✅ USDT永续合约 / USDT Perpetual
- ✅ 币本位永续合约 / Coin-Margined Perpetual
- ✅ 交割合约 / Delivery Futures
- ✅ 期权交易 / Options Trading
- ✅ 统一账户API / Unified Account API

### Bitget

- ✅ 现货API / Spot API
- ✅ 合约API (USDT/币本位) / Contract API
- ✅ 跟单交易API / Copy Trading API
- ✅ 杠杆API / Margin API
- ✅ 网格交易API / Grid Trading API
- ✅ WebSocket接口 / WebSocket Interface

### Bybit

- ✅ 统一账户API (V5) / Unified Account API
- ✅ 现货交易API / Spot Trading API
- ✅ 合约交易API / Derivatives Trading API
- ✅ 期权交易API / Options Trading API
- ✅ 市场数据API / Market Data API
- ✅ 资产管理API / Asset Management API

### OKX

- ✅ 交易API (现货/合约) / Trading API
- ✅ 市场数据API / Market Data API
- ✅ 账户API / Account API
- ✅ 杠杆/保证金API / Margin API
- ✅ 期权API / Options API
- ✅ WebSocket接口 / WebSocket Interface
- ✅ ETP/指数API / ETP/Index API

---

## 🔍 文档格式 / Documentation Format

每个API文档包含以下内容 / Each API documentation includes:

```markdown
# API接口名称 / API Endpoint Name

## 接口描述 / Endpoint Description
简要说明接口功能 / Brief description of endpoint functionality

## HTTP请求 / HTTP Request
- 方法/Method: GET/POST
- 端点/Endpoint: /api/v3/...

## 请求参数 / Request Parameters
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| symbol | STRING | YES | 交易对 |

## 请求示例 / Request Example
```python
import requests

url = "https://api.binance.com/api/v3/order"
params = {...}
response = requests.post(url, params=params)
```

## 响应参数 / Response Parameters
| 参数名 | 类型 | 说明 |
|--------|------|------|
| orderId | LONG | 订单ID |

## 响应示例 / Response Example
```json
{
  "orderId": 123456,
  "status": "NEW"
}
```
```

---

## 🚀 快速开始 / Quick Start

### 1. 查看特定交易所文档 / View Specific Exchange Documentation

```bash
# 查看Binance现货文档 / View Binance Spot docs
ls docs/binance-spot/

# 查看OKX交易API / View OKX Trading API
ls docs/okx/
```

### 2. 搜索特定API / Search for Specific API

```bash
# 使用grep搜索 / Search with grep
grep -r "GET /api/v3/order" docs/

# 或使用find / Or use find
find docs -name "*.md" | xargs grep "kline"
```

### 3. 在代码中使用 / Use in Code

```python
# 直接读取文档 / Read documentation directly
with open('docs/binance-spot/rest-api_order.md', 'r') as f:
    api_doc = f.read()
    # 传递给AI模型分析 / Pass to AI model for analysis
```

---

## 📦 如何获取 / How to Get

### 方法一：Clone整个仓库 / Method 1: Clone the Entire Repository

```bash
git clone https://github.com/yourusername/crypto-exchange-api-docs.git
cd crypto-exchange-api-docs
```

### 方法二：下载单个交易所文档 / Method 2: Download Single Exchange Docs

```bash
# 只下载Binance现货文档 / Download Binance Spot docs only
wget https://github.com/yourusername/crypto-exchange-api-docs/raw/main/docs/binance-spot.zip
```

---

## 🤝 贡献指南 / Contribution Guidelines

欢迎提交Issue和Pull Request！/ Welcome to submit Issues and Pull Requests!

### 贡献流程 / Contribution Process

1. **Fork** 本仓库 / Fork this repository
2. **Clone** 您的Fork / Clone your fork: `git clone https://github.com/YOUR_USERNAME/crypto-exchange-api-docs.git`
3. **创建分支** / Create branch: `git checkout -b feature/amazing-api`
4. **提交更改** / Commit changes: `git commit -m 'Add amazing API documentation'`
5. **推送分支** / Push branch: `git push origin feature/amazing-api`
6. **创建Pull Request** / Create Pull Request

---

## 📅 更新日志 / Changelog

### v1.0.0 (2026-04-21)
- ✨ 初始版本发布 / Initial release
- ✅ 支持5大交易所API文档 / Support 5 major exchange APIs
- ✅ HTML转Markdown格式优化 / HTML to Markdown conversion optimized
- ✅ 完整的目录结构 / Complete directory structure
- ✅ 1615个API文档页面 / 1615 API documentation pages

### 即将更新 / Coming Soon
- 🔄 自动同步官方最新文档 / Auto-sync official latest docs
- 🔄 增加更多示例代码 / More code examples
- 🔄 开发文档搜索工具 / Develop doc search tool

---

## ⚠️ 免责声明 / Disclaimer

### 中文版本

本项目仅用于教育和参考目的：

- 📚 文档来源于各交易所官方公开API文档
- ⚠️ 不对文档的实时性负责
- 🔒 请勿将本项目用于非法交易或操纵市场
- 💡 使用前请以官方文档为准

**重要提示**：加密货币交易存在风险，请谨慎操作！

### English Version

This project is for educational and reference purposes only:

- 📚 Documentation sourced from official public API documentation
- ⚠️ No responsibility for real-time accuracy
- 🔒 Do not use this project for illegal trading or market manipulation
- 💡 Always refer to official documentation before use

**Important**: Cryptocurrency trading involves risk. Please trade responsibly!

---

## 📞 联系与支持 / Contact & Support

- 🐛 发现Bug？请提交Issue / Found a bug? Submit an Issue
- 💡 有好建议？请提交Feature Request / Have suggestions? Submit a Feature Request
- 📧 商务合作 / Business inquiries: contact@example.com

---

## 📜 许可证 / License

本项目采用 [MIT License](LICENSE) 开源许可证。/ This project is licensed under the [MIT License](LICENSE).

---

## ⭐ 支持项目 / Support This Project

如果这个项目对您有帮助，请给我一个Star！/ If this project is helpful to you, please give it a Star!

```bash
git clone https://github.com/yourusername/crypto-exchange-api-docs.git
cd crypto-exchange-api-docs
git star
```

或者在GitHub页面点击 ⭐ 按钮 / Or click the ⭐ button on GitHub

---

<p align="center">
  Made with ❤️ for the crypto community
</p>

<p align="center">
  © 2026 Crypto Exchange API Docs. All rights reserved.
</p>
