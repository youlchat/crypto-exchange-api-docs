# 贡献指南

感谢您对 Crypto Exchange API Documentation 项目的关注！🎉

我们欢迎各种形式的贡献，包括但不限于：
- 🐛 报告Bug
- 💡 提出新功能建议
- 📝 改进文档
- 🔧 提交代码修复
- 🌐 翻译文档到其他语言

---

## 🚀 快速开始

### 1. Fork 本仓库

点击 GitHub 页面右上角的 "Fork" 按钮，或者：

```bash
# 在GitHub上Fork后，克隆到本地
git clone https://github.com/YOUR_USERNAME/crypto-exchange-api-docs.git
cd crypto-exchange-api-docs
```

### 2. 创建开发分支

```bash
# 基于main分支创建新分支
git checkout -b feature/improve-documentation
# 或者
git checkout -b fix/binance-kline-api
# 或者
git checkout -b translate/okx-to-english
```

### 3. 进行修改

进行您想要的修改，确保：
- ✅ 遵循现有的代码风格
- ✅ 添加清晰的提交信息
- ✅ 测试您的更改

### 4. 提交更改

```bash
# 添加更改的文件
git add .

# 提交更改（使用清晰的提交信息）
git commit -m "feat: 添加 Binance 现货K线API文档"
# 或者
git commit -m "fix: 修复 OKX 响应参数说明错误"
# 或者
git commit -m "docs: 更新 Bitget WebSocket 接口说明"
```

### 5. 推送到您的 Fork

```bash
# 推送到远程仓库
git push origin feature/improve-documentation
```

### 6. 创建 Pull Request

1. 在 GitHub 上打开您的仓库
2. 点击 "Compare & pull request" 按钮
3. 填写 PR 描述：
   - 描述您做了什么
   - 为什么需要这个更改
   - 相关的 Issue 编号（如果有）
4. 点击 "Create pull request"

---

## 📝 提交信息规范

请使用清晰的提交信息格式：

```
<type>: <subject>

[optional body]

[optional footer]
```

### Type 类型

- `feat`: 新功能
- `fix`: Bug 修复
- `docs`: 文档更改
- `style`: 代码格式（不影响代码运行的变动）
- `refactor`: 重构
- `perf`: 性能优化
- `test`: 测试相关
- `build`: 构建或依赖项变动
- `ci`: CI 配置变动
- `chore`: 其他改动

### 示例

```
feat: 添加 Binance 合约持仓API文档

- 新增持仓查询接口
- 添加请求参数说明
- 提供Python示例代码

Closes #123
```

---

## 🐛 报告 Bug

在报告Bug时，请包含：

### Bug 报告模板

```markdown
## Bug 描述
[清楚描述问题]

## 环境信息
- 操作系统：[如 macOS, Ubuntu 20.04]
- 文档版本：[如 v1.0.0]
- 相关交易所：[如 Binance]

## 重现步骤
1. 前往 '...'
2. 点击 '....'
3. 滚动到 '....'
4. 查看错误

## 预期行为
[描述您期望发生的情况]

## 实际行为
[描述实际发生的情况]

## 截图/日志
[如果有，请添加截图或错误日志]

## 参考链接
[官方文档链接等]
```

---

## 💡 提出新功能

我们很高兴听到您的建议！在 Issue 中请包含：

### 功能建议模板

```markdown
## 功能描述
[清楚描述您想要的功能]

## 使用场景
[描述这个功能将如何帮助您或其他用户]

## 建议的解决方案
[描述您想象中的实现方式]

## 参考链接
- 官方API文档：[链接]
- 其他项目的类似实现：[链接]

## 其他
[任何其他信息]
```

---

## 📖 文档贡献

### 文档更新

如果您发现文档：
- ❌ 过期或错误
- ⚠️ 缺少重要信息
- 📝 难以理解

请：

1. 检查官方最新文档
2. 提交 Issue 描述问题
3. 或者直接提交 PR 修正

### 新增文档

如果要为新API添加文档：

1. 找到对应的交易所目录
2. 创建新的 Markdown 文件
3. 使用标准格式（参考现有文件）
4. 包含所有必要的部分

---

## 🔍 代码审查流程

所有提交的 PR 都会经过审查：

1. **自动化检查** - 运行测试和linter
2. **人工审查** - 维护者会审查代码
3. **反馈** - 可能会有修改建议
4. **合并** - 批准后合并到主分支

### 审查标准

- ✅ 代码质量
- ✅ 文档完整性
- ✅ 测试覆盖
- ✅ 遵循项目规范

---

## 📜 许可证

通过贡献代码，您同意将您的作品以 [MIT License](LICENSE) 发布。

---

## ❓ 常见问题

### Q: 我不确定如何开始，怎么办？

A: 可以从以下开始：
- 查看现有的 [Issue](https://github.com/yourusername/crypto-exchange-api-docs/issues)
- 修复小错误或typo
- 改进文档的清晰度

### Q: 我的PR被拒绝了怎么办？

A: 别担心！这很正常：
- 仔细阅读反馈意见
- 根据建议进行修改
- 重新提交

### Q: 我可以贡献多大的改动？

A: 任何大小的贡献都可以：
- 小的：修复typo
- 中等：添加一个API文档
- 大的：添加整个交易所的文档

---

## 🎉 鸣谢

感谢所有贡献者！

<a href="https://github.com/yourusername/crypto-exchange-api-docs/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=yourusername/crypto-exchange-api-docs" />
</a>

---

## 📞 联系我们

- 💬 GitHub Discussions: [讨论区](https://github.com/yourusername/crypto-exchange-api-docs/discussions)
- 🐛 Issues: [问题追踪](https://github.com/yourusername/crypto-exchange-api-docs/issues)
- 📧 Email: contact@example.com

---

再次感谢您的贡献！🙏
