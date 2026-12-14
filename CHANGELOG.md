# 变更记录

本项目的所有重要变更都记录在此文件。

格式遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [未发布]

## [1.0.0] - 2026-12-14

### 新增

- 从《AI Agent 开发微信小程序 · 2026 版》第 2 章「实战篇」抽取 7 份模板，逐字节保真，
  独立为 txt，统一收纳在 `prompts/` 目录下：
  - `prompts/01-产品详细设计说明书-PDS-提示词模板.txt`（设计产品阶段）
  - `prompts/02-UI设计规范-提示词模板.txt`（原型设计阶段）
  - `prompts/03-可交互原型图-提示词模板.txt`（原型设计阶段）
  - `prompts/04-SDD工程规则-提示词模板.txt`（工程搭建阶段）
  - `prompts/05-云开发工程骨架-提示词模板.txt`（工程搭建阶段）
  - `prompts/06-功能拆解执行清单-提示词模板.txt`（功能实现阶段）
  - `prompts/07-微信云开发安全自查清单-模板.txt`（安全自查阶段）
- `assets/pipeline-overview.png`：实战篇首图（七阶段流水线），已压缩至 1400px 宽，
  在 README 顶部作为流程总览。
- `README.md`：流水线配图与阶段对照表、模板清单、三步使用法、仓库结构与已知问题、
  原文档获取方式（B 站 UP 主 SeekerLo 私信获取）。
  另加「关键词 / 适合谁」「你可能在找」「不适合的情况」与「发布到 GitHub 的建议」
  （About 文案 + 20 个 Topics），便于被搜索到。
- `CONTRIBUTING.md`：新增模板的命名与内容规范、Conventional Commits 提交规范。
- `LICENSE`（MIT）、`.gitignore`、`.gitattributes`。

### 说明

- 模板正文按原文截取，未做精简、改写或补写。`03` 在原文中即为中断状态（代码围栏未闭合），
  本版本如实保留至中断处，详见 README「已知问题」。
- 全部 txt 使用 UTF-8（无 BOM）、LF 换行的纯文本，便于整段复制粘贴到任意对话窗口。

[未发布]: https://github.com/OWNER/REPO/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/OWNER/REPO/releases/tag/v1.0.0
