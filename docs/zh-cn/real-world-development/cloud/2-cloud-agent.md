---
title: "练习 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义说明][previous-lesson] |
|:--|

几乎所有组织都会面对技术债务，例如尚未解决的安全问题、需要更新的旧代码，或因缺少时间而长期搁置在积压工作中的功能请求。GitHub Copilot cloud agent 可以自主执行更新代码、添加功能等任务。完成后，它会创建草稿 PR，供开发者审查。这样可以将繁琐任务交给智能体处理，加快开发流程，让开发者专注于更重要的工作。

本练习将介绍如何使用 Copilot cloud agent：

- 自定义代码生成环境。
- 确保操作以安全的方式执行。
- 了解明确界定 issue 范围的重要性。
- 将 issue 分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务需要处理。最初受雇开发网站的承包商没有妥善编写文档——事实上，代码完全缺少文档。团队希望首先为应用中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队准备改善游戏发现体验。他们希望在每款游戏的详情页中显示相关游戏，也就是同一类别中的其他游戏，让用户可以继续浏览。目前不要求实现完整、精致的功能；团队只需要一个可用于 UX 验收测试的版本。此需求目前是开发阻碍，但还有优先级更高的 issue。

这两项工作都可能很快被推迟，因此适合分配给 Copilot cloud agent。它可以异步处理任务，开发者则继续做其他工作，之后再回来审查 Copilot 的成果并确认一切符合预期。

## 了解 GitHub Copilot cloud agent

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) 可以像开发者一样在后台执行任务。可以通过多种方式启动工作，例如[将 GitHub issue 分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配任务后，Copilot 会创建草稿 pull request 来跟踪进度、设置工作环境并开始处理任务。无论会话仍在运行还是已经完成，都可以查看它的过程。待方案准备好供审查时，Copilot 会在 pull request 中提及你。

## 明确界定说明范围的重要性

GitHub Copilot 没有魔法——它不能代替思考。看似简单的操作也可能包含复杂细节，因此[为 Copilot cloud agent 明确界定任务范围][cloud-agent-best-practices]至关重要。把它当作 AI 结对程序员：分阶段工作、学习、试验并不断调整。引入生成式 AI 并不会改变软件开发的基本原则。

## 此存储库中的自定义说明

前面的练习介绍了自定义说明，以及它们如何指导 Copilot。如果已经完成自定义说明的实践练习，就见过 `.github/copilot-instructions.md` 的效果；如果还没完成，现在可以快速查看。分配任务给 Copilot cloud agent 前，先以只读方式检查此存储库中已有的说明文件，之后就能观察它们的影响。

在存储库的 GitHub Web UI 中打开以下文件；如果已有正在运行的 Codespace，也可以在那里查看：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：注意 `applyTo` frontmatter，它将这些说明限定于 `**/*.test.ts` 文件。

下一节将 `Code lacks documentation` issue 分配给 cloud agent 时，请留意 pull request 中的 TSDoc 文档注释、TypeScript 约定和文件注释头。这些要求来自上述说明文件。后续练习审查 PR 时还会再次检查。

## 为 Copilot cloud agent 设置开发环境

无论由谁编写代码，通常都需要准备特定环境并运行一些设置脚本，确保所有内容处于正常状态。将任务分配给 Copilot 时也是如此，因为它的工作方式类似软件工程师（SWE）。

Cloud agent 使用 [GitHub Actions][github-actions] 环境执行任务。可以创建[专用设置工作流][setup-workflow]，在 Copilot 开始工作前准备开发工具和依赖项。工作流配置在 `.github/workflows/copilot-setup-steps.yml` 中。本实验已经预先配置好它，以便顺利完成流程并提供学习机会。此工作流会确保 Copilot 可以使用 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及单个 Astro 应用已迁移并填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 可在存储库的“Actions”选项卡中测试这些设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 为这些步骤配置所需的最低权限。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 如果要在设置步骤中克隆存储库（例如安装依赖项），需要 `contents: read` 权限。如果未在设置步骤中克隆，Copilot 会在步骤完成后自动克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现在基于 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，为构建和测试准备数据。
      - name: Set up the database
        run: npm run db:setup
```

此文件与其他 GitHub 工作流类似，但有几个要点：

- 它只包含一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理 pull request 前，GitHub Actions 会先执行此作业。
- 注意 `workflow_dispatch` 触发器。它允许你在存储库的 **Actions** 选项卡中手动运行工作流。这有助于验证工作流是否成功，而不必等 Copilot 启动它。

## 添加文档

虽然大家都知道文档很重要，但多数项目的文档要么已经过时，要么完全缺失。这类技术债务常常无人处理，从而降低工作效率、增加维护代码库的难度，也让新开发者更难加入团队。Copilot 擅长创建文档，因此这是分配给 Copilot cloud agent 的理想任务。它会在后台生成所需文档，之后的练习会审查结果。

1. 在新的浏览器选项卡中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue**，打开新 issue 对话框。
4. 选择 **Blank issue** 创建新 issue。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. 选择 **Create** 创建 issue。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

   ![将 issue 分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
10. 选择 **Pull Requests** 选项卡。
11. 打开刚创建的 pull request（PR），其标题类似 `[WIP]: Code lacks documentation`。如果列表中没有新 PR，请稍等片刻并刷新浏览器。
12. 几分钟后，Copilot 应会在 PR 中创建待办事项列表。

> [!NOTE]
> Copilot 的待办列表可能需要几分钟才会显示出来。Copilot 正在创建工作环境（运行前面介绍的工作流）、分析项目并确定合适的处理方式。

13. 审查列表及其计划完成的任务。
14. 向下滚动 pull request 时间线，查看 Copilot 已开始处理 issue 的更新。
15. 选择 **View session** 按钮。

   ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新窗口，才能看到更新后的状态指示器。

16. 浏览实时会话，了解 Copilot 如何解决问题，包括探索代码并了解当前状态、暂停思考并选择合适的计划，以及编写代码。

这可能需要几分钟。Copilot cloud agent 的主要用途之一是异步执行任务，让我们可以专注于其他工作。现在利用这一特点，再分配一项任务给 Copilot cloud agent，同时开始编写代码，为应用添加功能。

## 在游戏详情页添加相关游戏部分

如前所述，GitHub Copilot cloud agent 的一大优势是可以拆分工作：你专注于一组任务时，它可以处理另一组任务。为设计团队添加相关游戏部分也许不需要很长时间，但这段时间仍可用于其他工作。现在将任务分配给 Copilot cloud agent。

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue**，打开新 issue 对话框。
4. 选择 **Blank issue** 使用空白模板。
5. 将 **Title** 设置为 `Show related games on the game details page`。
6. 将 **Description** 设置为：

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. 选择 **Create** 创建 issue。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

   ![将 issue 分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

不久后，issue 中的第一条评论旁边会出现 👀，表示 Copilot 已开始处理！

![Copilot 使用眼睛表情符号表示正在处理 issue](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在处理第二项请求！Copilot cloud agent 的工作方式类似软件工程师，因此无需主动监控；等它完成后再审查即可。现在开始了解如何创建和使用自定义智能体。

## 总结和后续步骤

本节介绍了 [GitHub Copilot cloud agent][copilot-agents]。可以将 issue 分配给 cloud agent，让它异步处理任务。可以用 Copilot 处理技术债务、创建新功能，或协助将代码从一个框架迁移到另一个框架。

你了解了以下内容：

- 自定义代码生成环境。
- 确保操作以安全的方式执行。
- 明确界定 issue 范围的重要性。
- 将 issue 分配给 Copilot。

Cloud agent 正在后台工作，现在可以开始创建和使用自定义智能体。[Copilot cloud agent 也可以使用 MCP 服务器][cloud-agent-mcp]，并且能读取前面模块介绍的自定义说明。

## 资源

- [关于 Copilot cloud agent][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot cloud agent 设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
