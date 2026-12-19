---
title: "练习 5：迭代优化 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作成果

在本实验中，你与 GitHub Copilot 一起完成了多项改善用户体验和添加功能的任务。你请 Copilot 为代码添加文档、实现供设计团队迭代优化的相关游戏功能，以及实现包括高对比度和浅色模式开关在内的无障碍功能。现在来检查代码变更；如有需要，也可以向 Copilot 提供反馈，进一步完善成果。

### 场景

如前所述，引入生成式 AI 并不会改变软件设计和 DevOps 的基本原则。我们始终需要审查生成的代码，并遵循常规 DevOps 流程。接下来审查 GitHub Copilot 为文档、相关游戏功能和无障碍功能提出的变更，然后再为团队其他成员启用审查。

## 安全和 GitHub Copilot cloud agent

Copilot cloud agent 会异步且无人监督地执行任务，因此需要遵守一些安全限制：

- Copilot 只能读取存储库，并且**只能**写入用于编写代码的分支。
- Cloud agent 在 GitHub Actions 中运行，并在单独的临时环境中工作。
- GitHub Actions 工作流每次运行前都需要经过人工批准。
- 默认情况下，[外部资源访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括 MCP 服务器。

## 审查生成的文档

先查看 GitHub Copilot cloud agent 创建的第一个 pull request（PR），其中包含代码文档。通过 GitHub.com 上的标准 PR 界面完成审查。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认只能有限访问外部资源，包括外部 MCP 服务器。如有需要，可以[自定义或禁用 Copilot cloud agent 的防火墙][agent-firewall]。

1. 返回 github.com 上的存储库。
2. 选择 **Pull Requests**，打开 pull request 列表。
3. 打开标题类似 **Add missing documentation** 或者描述更完整的 pull request。

> [!NOTE]
> 如果 Copilot 仍在处理任务，pull request 会带有 **[WIP]** 标记。此时请等待 Copilot 完成工作。这可能需要几分钟，可以休息一下或回顾迄今为止学到的内容。

4. PR 准备就绪后，选择 **Files changed** 选项卡并审查变更。

   ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 查看新代码，其中包括新生成的 TSDoc 文档注释及其他文档。具体变更会因结果而异。

   浏览变更时，查找 TSDoc 文档注释、TypeScript 约定和文件注释头。这些要求来自第 2 课开始时审查的自定义说明文件。

6. 审查完更新并确认内容正常后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有等待批准的工作流指示器。
8. 如果有等待批准的工作流，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

9. 工作流应会进入 pull request 检查队列。如果一切正常，单个 Astro 应用的项目检查就会通过。这可能需要几分钟。

## 请求 GitHub Copilot 修改内容

与 Copilot 协作处理 pull request 并非单向过程。你可以像提及团队其他成员一样，在 PR 评论或代码行内评论中提及 Copilot。Copilot 会读取评论，并启动新的会话来处理请求。由于结果具有非确定性，无法提供一条适用于所有情况的固定提示。可以要求 Copilot：

- 在每个代码文件顶部添加简要说明文件用途的注释头。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，介绍 Astro 应用结构。

1. 添加一条评论，请求修改生成的文档，并像提及其他用户一样标记 **@copilot**。可以使用上述建议，或提出其他希望 Copilot 为代码库补充的文档要求。
2. 选择 **View Session**，查看 Copilot 执行修改的过程。注意 Copilot 会启动新会话来完成更新。
3. 选择 **Back to pull request** 可返回 pull request。

   ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成修改后，pull request 中应会出现新的提交。
5. 选择 **Files changed** 选项卡，审查变更。

可以继续迭代，直到满意为止。之后，可以将 PR 从草稿状态改为准备审查，并合并到主分支。

![将 PR 转为可审查状态](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

现在回到 Copilot 为解决“在游戏详情页显示相关游戏” issue 而创建的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Show related games on the game details page** 或者描述更完整的 PR。
4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 审查更新并确认内容正常后，返回 **Conversation** 选项卡并向下滚动。
6. 查看是否有等待批准的工作流指示器。
7. 如果有等待批准的工作流，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

8. 工作流应会进入 pull request 检查队列。如果一切正常，单个 Astro 应用的项目检查就会通过。这可能需要几分钟。
9. **可选：**可以在 Codespace 中检出此分支，手动测试相关游戏功能。打开 Codespace 终端，并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名，例如 **copilot/fix-8**）：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot 已经实现了相关游戏功能！和之前一样，可以继续迭代并要求 Copilot 更新。例如，可以要求它调整显示的相关游戏数量，或添加文件注释头和 TSDoc 文档注释（请记住：分配此任务时，你还没有更新自定义说明！）。和之前一样，可以在 **Conversation** 选项卡中添加评论，Copilot 会读取评论并启动新会话。

## 审查无障碍功能

最后，审查使用无障碍自定义智能体实现的功能。此 PR 应同时包含第 3 课中分配的高对比度模式，以及第 4 课在智能体控制台中提出的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Add high contrast mode to website** 或者描述更完整的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，pull request 会带有 **[WIP]** 标记。此时请等待 Copilot 完成工作，可能需要几分钟。

4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 审查实现，重点检查：
   - 用于切换模式的 UI 组件。
   - 使用本地存储保存用户偏好。
   - 高对比度和浅色模式的 CSS 或样式变更。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript 代码。
6. 审查更新并确认内容正常后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有等待批准的工作流指示器。
8. 如果有等待批准的工作流，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

9. 工作流应会进入 pull request 检查队列。如果一切正常，单个 Astro 应用的项目检查就会通过。这可能需要几分钟。
10. **可选：**可以在 Codespace 中检出此分支，手动测试无障碍功能。打开 Codespace 终端，并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名）：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   然后启动应用，在浏览器中测试高对比度和浅色模式开关，并确认它们可以正常工作，且在重新加载页面后仍会保留设置。

请注意，无障碍自定义智能体如何引导 Copilot 按照无障碍最佳实践实现这些功能。如果发现无障碍方面的问题或改进点，可以像处理之前的 PR 一样，在评论中标记 **@copilot** 并请求更新。

## 可选练习——继续委派工作

Cloud agent 最适合处理真实的积压工作，让你可以转而处理其他事项。可以练习将更多 issue 提交到存储库并分配给 Copilot。例如：

- 在游戏详情页创建支持者意向表单。
- 为游戏列表页实现分页。
- 为数据访问 helper 添加输入验证和错误处理。

## 总结

你已完成 Cloud agent 环境的学习。在这些课程中，你：

- **检查了存储库附带的自定义说明文件**，以便之后观察它们对 cloud agent 输出的影响。
- **将 issue 分配给 Copilot cloud agent**，并观察它如何设置环境、制定计划并异步执行任务。
- **创建并使用自定义智能体**完成无障碍工作，添加高对比度和浅色模式切换开关。
- **使用 Copilot agents 页面作为控制台**，在无障碍会话执行期间监控并引导它。
- **审查并迭代优化了 cloud agent 的 pull request**，通过标记 `@copilot` 请求修改并批准工作流。

## 回顾和后续步骤

你已完成 Cloud agent 环境的学习。如果想继续探索，其他环境可以补充本次实践的内容：

- 🖥️ **[VS Code 环境](../../vscode/)**——直接在 IDE 中探索 Copilot Chat 智能体模式和 MCP 集成。
- 💻 **[CLI 环境](../../cli/)**——从终端交付两个经过审查的变更，学习 Plan 和 Autopilot 模式、智能体技能、自定义 QA 智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate` cloud agent 桥接。

在自己的存储库中，还可以尝试以下后续任务：

- 将重构或测试覆盖率 issue 分配给 cloud agent。
- 为其他领域创建自定义智能体。
- 为其他技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot cloud agent 设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot cloud agent 防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
