---
title: "练习 5 - 自定义并使用 quality-checks 技能"
description: "探索现有的 quality-checks 技能，自定义报告格式，并用它验证筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

编写代码不只是写代码。我们已经手动验证代码是否正常运行，也使用说明文件确保代码符合标准。但测试、lint 和持续集成 (CI) 的其他环节又该如何处理？

这类任务最适合使用**智能体技能**！技能可以帮助 Copilot 了解如何正确执行这些操作。

在本课中，你将：

- 探索现有的 `quality-checks` 技能。
- 自定义技能结果的报告格式。
- 重新加载并运行技能。

## 场景

Tailspin Toys 使用 `quality-checks` 技能运行单元测试、lint 和类型检查。团队希望改进报告格式，让结果更易于阅读。

## 说明、脚本和资源

智能体技能将可复用的任务说明、可执行脚本和辅助资源打包在一起，由智能体按需加载。技能的核心是一个以技能名称命名的文件夹，其中包含 Markdown 文件 `SKILL.md`。Markdown 文件中包含技能名称和描述的 frontmatter、功能概述，以及说明何时应调用该技能的指导。文件夹还可以包含供技能调用时使用的脚本和其他资源子文件夹。

> [!NOTE]
> 技能不一定需要包含其他文件夹或文件。Tailspin Toys 的 `quality-checks` 技能仅包含 `SKILL.md`，因为它使用项目现有命令。

技能可以存放在项目的 `.github/skills` 文件夹中，作为团队共享和复用的存储库资源；也可以全局存放在 `~/.copilot/skills` 中。

## 探索技能

现在查看 Tailspin Toys 团队创建的 `quality-checks` 技能，了解它如何运行单元测试、lint 和类型检查。

1. 返回 Codespace，在 Codespaces 编辑器中打开 `.github/skills/quality-checks/SKILL.md`。
2. 阅读文件顶部的 `name` 和 `description`。描述有助于 Copilot 判断何时调用技能。
3. 阅读说明，了解它们如何引导 Copilot 执行测试和 lint。
4. 注意技能目前还没有 **Results output formatting** 部分。

## 更改技能前先运行一次

可以直接通过 Copilot CLI 调用技能，也可以使用自然语言提出请求。现在请 Copilot 运行该技能的三项检查。

1. 返回处于 Interactive 模式的筛选功能对话。
2. 使用以下提示：

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 查看最终报告。

## 自定义报告

我们希望报告能说明运行了什么、是否成功，以及工具实际报告的结果。现在更新技能，让它生成这种报告。

1. 返回 `.github/skills/quality-checks/SKILL.md`。
2. 在文件末尾添加以下部分：

   ```markdown
   ## 结果报告格式

   完成后，报告运行过的每条命令，并说明其通过、失败或受阻。只有工具实际报告时，才包含测试数量、持续时间、错误、警告和其他指标。对失败项或阻碍项指出后续操作，绝不要将跳过或未完成的检查描述为已通过。
   ```

3. 文件会自动保存。

## 运行更新后的技能

现在来看看更新后的效果！Copilot CLI 无需重启对话即可重新加载编辑后的技能。

1. 输入：

   ```plaintext
   /skills reload
   ```

2. 使用与之前完全相同的提示：

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 查看最终报告，并与首次运行的报告进行比较。

## 总结和后续步骤

你已自定义并使用现有的智能体技能。在本课中，你：

- 探索了用于单元测试、lint 和类型检查的 `quality-checks` 技能。
- 自定义了技能结果的报告格式。
- 重新加载并运行了技能。

这项更改会与筛选功能一起纳入最终功能 PR。接下来，通过 [Playwright MCP 服务器][next-lesson]让 Copilot 直接与网站交互。

## 更多技能示例

以下社区示例仅供参考，并非本工作坊中的额外任务：

- [Agent Skills 规范][skill-spec]
- [贡献工作流：`make-repo-contribution`][contribution-example]
- [需求文档：`prd`][prd-example]
- [图表及其打包的导出脚本：`drawio`][drawio-example]
- [浏览器测试：`webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
