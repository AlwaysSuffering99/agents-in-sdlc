---
title: "第 8 课 - 创建并合并功能 PR"
description: "一并审查筛选功能、指令、技能更新、QA 配置文件和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

筛选实现、指令更新、技能更新、质量保证 (QA) 配置文件和测试已保存在同一分支上。现在一并审查这些内容，并创建拉取请求。你已自行合并星级评分拉取请求 (PR)；这次将让 **Agent Merge** 管理该流程。

> [!NOTE]
> 通常，我们会将功能、指令更新、技能更新和 QA 智能体拆分为几个独立的 PR。为简化工作坊流程，这里将整个筛选和质量工作流保留在同一会话和分支中，并将所有工作纳入此 PR。

本课将介绍如何：

- 了解 Agent Merge 及其如何自动执行合并生命周期。
- 检查完整的功能 PR 和验证证据。
- 仅在审查后授权 Agent Merge，并确认 PR 已合并。

## 场景

在整个筛选工作流中，你使用 Copilot 规划、实现并验证了功能。现在，Tailspin Toys 希望自动执行剩余的 PR 工作，同时仍由开发人员控制合并授权。

## Agent Merge 简介

**Agent Merge** 会自动处理在 GitHub Copilot app 中合并 pull request 所需的后续工作。启用后，应用会话会读取 PR 并处理阻止它合并的问题——修复失败的持续集成 (CI) 检查、回复审查意见，并在需要时执行变基——然后在 GitHub 允许时合并。此功能在后台运行，应用重启后仍会继续，并在 PR 合并后自动关闭。

到目前为止，你都是自行选择 **Merge pull request**。Agent Merge 可以代为处理这项工作，但它仍需要你的明确授权才能编辑代码和合并。授予合并权限前，请先审查它可执行的操作和已完成的工作。

## 使用 Agent Merge 管理 PR

代码已全部创建并审查完毕，现在可以让 Agent Merge 管理 PR 流程。

1. 使用智能体选择器选择 **Default agent**。
2. 选择 **Create PR** 旁的下拉菜单。
3. 选择 **Agent Merge**。按钮会显示为 **Agent Merge**。
4. 选择 **Agent Merge** 按钮以启动流程。仅选择下拉菜单中的选项并不会开始执行。

Agent Merge 流程随即启动。它将：

- 创建包含标题和描述的 pull request。
- 如果会话从 issue 启动，则在描述正文中引用相关 issue。
- 对目标分支执行变基或处理可能的合并冲突。
- 监控 CI 流程，确保所有检查通过。
- 监控其他开发者或 Copilot 代码审查提供的 PR 反馈，并进行更新以解决这些意见。
- 可选择在所有操作成功后自动合并 PR。

让 Agent Merge 在所有检查通过后合并 PR！

5. 授予合并权限前，审查 PR 差异和验证证据。
6. 选择 **Agent Merge** 旁的下拉菜单。
7. 确认 **Merge pull request** 旁边有勾选标记。
8. 明确要求智能体合并：

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. 跟进进度并处理报告的阻碍。继续之前，确认 PR 状态为 **Merged**；仅启用合并权限或智能体仍在运行，并不能证明 PR 已成功合并。

> [!IMPORTANT]
> Agent Merge 不会绕过存储库保护或缺失的权限。继续之前，请先解决这些阻碍。

## 总结与后续步骤

你已自动执行开发流程中的多个环节，包括生成代码、测试和验证代码，以及管理 pull request。你：

- 了解了 Agent Merge 及其如何自动执行合并生命周期。
- 检查了完整的功能 PR 和验证证据。
- 仅在审查后授权 Agent Merge，并确认 PR 已合并。

接下来，你将探索**画布**，这是一种与智能体共同规划和可视化工作的更丰富方式。继续学习[第 9 课 - 探索并创建画布][next-lesson]。

## 资源

- [使用 GitHub Copilot app 管理议题和拉取请求][managing-issues-prs]
- [关于 GitHub Copilot app][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app