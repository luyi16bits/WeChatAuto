# Changelog

本项目遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/) 格式，版本号遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。

---

## [1.0.0] - 2026-06-20

### Added

- 即时发送：输入联系人、消息和图片，一键发送微信消息
- 定时发送：Cron 表达式定时任务，自动在指定时间发送
- 命令行模式：`--send` 参数支持 CLI 发送消息
- QProcess 子进程隔离架构，彻底解决 COM 线程冲突闪退问题
- 适老化 UI：大字体、高对比度、绿色系配色方案
- 系统托盘支持，最小化到托盘后台运行
- 微信路径五层降级自动发现
- 任务持久化 JSON 存储，重启自动恢复
