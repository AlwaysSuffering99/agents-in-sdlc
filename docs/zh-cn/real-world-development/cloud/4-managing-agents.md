---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前两节练习中，你让 Copilot cloud agent 承担了三个独立任务，用于改善用户体验并添加功能。cloud agent 虽然可以异步自主工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给 cloud agent 的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个控制台中，可以查看所有包含未关闭 pull request（PR）的智能体任务、探索已执行的操作，还可以引导正在进行的会话。

在本节中，你将：

- 浏览智能体页面，监控 cloud agent 任务。
- 在进行中的会话中提出额外功能要求。

## 场景

将任务分配给智能体以实现高对比度模式后，团队发现也适合同时添加浅色模式。既然正在更新网站样式并增加切换功能，就可以将两项功能一起实现。你将引导智能体，同时添加浅色模式和高对比度模式。

## 查看 Copilot cloud agent 任务

查看当前分配给 Copilot cloud agent 的所有任务状态。

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主区域和左侧区域中的任务列表。列表应包含已分配给 Copilot 的任务，包括：
   - 更新代码文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，其中可能包括：
   - 从存储库检出代码。
   - 为 Copilot 创建工作环境。
   - 设置 MCP 服务器。
   - 执行完成分配任务所需的其他步骤。

> [!NOTE]
> 列出的具体步骤会因 Copilot 当前的工作状态和执行方案而异。

4. 还要查看右侧的 pull request（PR）窗格。可以在其中查看 PR 和已更改的文件，以便进一步监控。

## 引导 cloud agent

现在已经了解当前正在执行的任务，可以要求 Copilot 在实现高对比度模式时一并添加浅色模式。

1. 选择与添加高对比度模式相关的会话。会话标题因 Copilot 使用的名称和当前工作状态而异。

   ![智能体控制台中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它显示已完成设置并开始工作。出现类似以下消息时，表示智能体已经开始执行任务。
3. 在 **Steer active session while Copilot is working** 对话框中，添加以下提示：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Copilot agents 页面中突出显示了“Steer active session while Copilot is working”对话框的 cloud agent 任务屏幕截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 会确认收到提示，并将其纳入工作流程。

## 让 Copilot 继续工作

和之前一样，Copilot 会继续处理更新后的任务！它会先完成发送消息时正在执行的步骤，再将新要求纳入工作流程。

这同样需要几分钟，不妨趁此机会回顾迄今为止学到和探索的内容。

## 总结和后续步骤

本节介绍了 Copilot agents 页面——这是监控和引导 GitHub Copilot cloud agent 任务的中心位置。在这里可以跟踪所有正在进行和已完成的任务、审查正在执行的工作，还可以重定向执行中的任务，调整范围或提供更多指导。

你了解了以下内容：

- 使用智能体控制台和智能体页面监控 cloud agent 任务。
- 重定向正在进行的会话，要求添加额外功能。

Copilot 正在完成无障碍功能。接下来，[迭代优化 Copilot 创建的 pull request][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
