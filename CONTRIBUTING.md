# 贡献指南

感谢你愿意让这套模板更好用。本仓库是**纯文本文档仓库**，改动几乎不涉及代码，规则很简单。

## 可以贡献什么

| 类型 | 说明 | 提交类型 |
| :--- | :--- | :--- |
| 新增模板 | 覆盖实战篇之外但同属这条流水线的阶段（如联调、灰度发布） | `feat(prompts)` |
| 修正正文 | 错别字、断行、代码围栏、占位符不一致（如 `【填写】` 写成 `[填写]`） | `fix(prompts)` |
| 补充说明 | README / CHANGELOG / 用法经验 | `docs` |
| 结构调整 | 编号、命名、目录 | `refactor` 或 `chore` |

## 新增模板的规范

1. **文件名**：`prompts/NN-主题-类型.txt`。所有模板统一放在 `prompts/` 目录下，
   不要放在仓库根目录。`NN` 为两位序号，按流水线顺序排；类型取 `提示词模板` / `模板`。
2. **正文不加包装**：不要在 txt 里加"以下是提示词""请复制使用"之类的说明文字。
   文件必须能被**整段选中、直接粘贴**到对话窗口并正常工作。
3. **保留四段结构**：角色 → 任务 → 输入（我提供的信息）→ 约束与输出要求。
   缺失信息用 `【填写】` 或 `<...>` 占位，并在模板内给出"信息确认机制"。
4. **编码**：UTF-8（无 BOM），LF 换行。仓库已通过 `.gitattributes` 统一。
5. **同步更新**：`README.md` 的模板清单表格 +「你可能在找」表 + `CHANGELOG.md` 的 `[未发布]` 段，
   缺一不可。新模板涉及新概念时，顺带把它加进 README 顶部的「关键词」行——这是别人搜到它的入口。

## 不要做的事

- **不要"优化"原文表述**。模板是逐字抽取的，改写会让它和原文对不上，
  也会让"这段话是作者写的还是贡献者写的"变得无法追溯。想改进请新增一份，别动原文件。
- **不要补写原文缺失的部分**。比如 `03` 的中断处，留空比臆测可靠。
- **不要提交二进制文件、截图、压缩包**。唯一的例外是 `assets/` 下的 README 配图，
  新增配图请先压到 500 KB 以内（宽度 1400px 足够）。

## 提交规范

采用 [Conventional Commits](https://www.conventionalcommits.org/zh-hans/1.0.0/)：

```
<类型>(<范围>): <简短描述>
```

- **类型**：`feat` 新功能 · `fix` 修复 · `docs` 文档 · `style` 格式 · `refactor` 重构 ·
  `perf` 性能 · `test` 测试 · `build` 构建 · `ci` 流水线 · `chore` 杂项 · `revert` 回滚
- **范围**（可选）：`prompts` / `readme` / `changelog`
- **描述**：中文或英文皆可，祈使句，不超过 50 字，结尾不加句号
- **正文**（可选）：说明"为什么改"，一行一件事，每行不超过 72 字

### 示例

```
feat(prompts): 新增灰度发布阶段提示词模板
fix(prompts): 修正 06 模板中任务编号的措辞
docs(readme): 补充 01 先于 02 的顺序说明
chore: 忽略 IDE 配置目录
```

标准提交流程：

```bash
git checkout -b feat/xxx          # 从 main 切分支
git add .
git commit -m "feat(prompts): 新增 xxx 模板"
git push -u origin feat/xxx       # 然后在 GitHub 上开 Pull Request
```

一个提交只做一件事。文档类改动请顺带核对 README 表格与 CHANGELOG 是否已同步。

## 首次纳入 Git（本仓库尚未初始化）

生成这套文件时本机没有安装 Git，因此目录里还没有 `.git`。安装 Git 后，在项目根目录执行：

```bash
git init -b main

git add .gitignore .gitattributes LICENSE
git commit -m "chore: 初始化仓库骨架"

git add prompts/
git commit -m "feat(prompts): 新增实战篇提示词模板 7 份"

git add README.md assets/
git commit -m "docs(readme): 新增流水线配图与模板清单"

git add CHANGELOG.md CONTRIBUTING.md
git commit -m "docs: 新增变更记录与贡献指南"

git tag -a v1.0.0 -m "v1.0.0 首个版本：实战篇 7 份模板"
```

推送到 GitHub（仓库建好、且**不要**勾选 Add a README / .gitignore / license，本地已有）：

```bash
git remote add origin https://github.com/luojxcode/wechat-miniprogram-agent-prompts.git
git push -u origin main --tags
```

提交前建议先确认 `git config user.name` 与 `git config user.email` 已设置，否则提交记录的作者是空的。
