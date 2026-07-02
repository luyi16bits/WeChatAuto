# Contributing to WeChatAuto

感谢你对 WeChatAuto 的关注！以下是参与贡献的指南。

## 行为准则

本项目遵循 [贡献者公约](CODE_OF_CONDUCT.md)，请在所有项目互动中遵守。

## 如何贡献

### 报告 Bug

1. 在提交 issue 前，搜索已有 issues 确认是否已被报告
2. 使用清晰的标题描述问题
3. 提供复现步骤、预期行为和实际行为
4. 附上你的环境信息（Windows 版本、Python 版本、微信版本）

### 提交功能请求

1. 描述你希望添加的功能及其使用场景
2. 说明为什么这个功能对项目有价值

### 提交代码

1. Fork 本仓库
2. 创建特性分支：`git checkout -b feature/your-feature-name`
3. 编写清晰、有注释的代码
4. 确保代码风格与项目一致
5. 提交前测试你的更改
6. 提交 Pull Request，描述你的更改内容和理由

## 开发环境

```bash
# 克隆仓库
git clone https://github.com/your-username/WeChatAuto.git
cd WeChatAuto

# 安装依赖
pip install PyQt5 wxauto

# 运行主程序
python WeChatAuto.py
```

## 代码风格

- Python 代码遵循 PEP 8
- 变量和函数使用 snake_case 命名
- 类使用 PascalCase 命名
- 中文注释和文档
- 类型注解推荐使用

## 许可证

贡献的代码将在 [AGPL v3](LICENSE) 下发布。
