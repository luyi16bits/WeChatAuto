# WeChatAuto

基于 PyQt5 + wxauto 的 Windows 微信自动化工具。

> **版本**: v1.0.0 · **许可证**: AGPL v3 · **平台**: Windows 10/11

---

## 项目结构

```
WeChatAuto/
├── WeChatAuto.py              # 主程序（GUI + 任务调度）
├── auto_test.py               # 独立命令行发送脚本
├── wechat.ico                 # 应用图标
├── README.md                  # 项目首页
├── LICENSE                    # AGPL v3
├── CONTRIBUTING.md            # 贡献指南
├── CODE_OF_CONDUCT.md         # 贡献者公约
├── CHANGELOG.md               # 发布历史
├── SECURITY.md                # 安全策略
├── .gitignore                 # Git 忽略规则
├── docs/
│   └── 技术文档.md             # 技术白皮书
├── .trae/
│   ├── specs/                 # 开发规格文档
│   └── documents/             # 实现计划文档
└── wxauto_logs/               # wxauto 运行日志
```

## 功能

- **即时发送** — 输入联系人名称、消息文本和图片路径，一键发送
- **定时发送** — 设置 cron 表达式定时任务，自动在指定时间发送消息
- **设置管理** — 自动发现微信路径，支持手动指定
- **命令行模式** — 支持 `--send` 参数在命令行中直接发送消息
- **子进程隔离** — 发送操作在独立 QProcess 中运行，避免阻塞主界面

## 依赖

- Python 3.8+
- PyQt5
- wxauto

## 安装

```bash
pip install PyQt5 wxauto
```

## 使用

### 图形界面

```bash
python WeChatAuto.py
```

### 命令行发送

```bash
python WeChatAuto.py --send --recipient "联系人名称" --text "消息内容"
python WeChatAuto.py --send --recipient "联系人名称" --image "图片路径.png"
```

## 定时任务

定时任务使用标准 5 字段 cron 表达式：

| 表达式              | 含义             |
| ------------------- | ---------------- |
| `0 8 * * *`         | 每天早上 8:00    |
| `30 12 * * 1-5`     | 工作日中午 12:30 |
| `0 9 1 * *`         | 每月 1 号 9:00   |

定时任务保存在 `tasks.json` 文件中，程序启动时自动加载。

## 架构

采用 **QProcess 子进程隔离架构**，每次发送操作启动独立 Python 子进程执行 wxauto 脚本，彻底解决 COM 线程冲突导致的闪退问题。详见 [技术文档](docs/技术文档.md)。

## 许可证

GNU Affero General Public License v3.0
