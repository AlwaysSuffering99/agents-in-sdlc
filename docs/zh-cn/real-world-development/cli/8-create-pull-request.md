---
title: "练习 8 - 创建并合并功能 PR"
description: "一起审查筛选功能、说明、技能更新、QA 配置文件和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选功能实现、说明更新、技能更新、质量保证（QA）配置文件和测试都已保存在同一分支上。现在可以一起审查这些内容并创建 pull request。之前的星级评分 pull request（PR）是你手动合并的；这一次将使用 **Agent Merge** 管理合并流程。

> [!NOTE]
> 正常情况下，会把功能、说明更新、技能更新和 QA 智能体拆分到几个独立的 PR 中。为简化本工作坊，我们在同一段对话和同一分支中完成了整个筛选和质量工作流，并将所有更改放入这个 PR。

在本节中，你将：

- 了解 Agent Merge 以及它如何自动管理合并生命周期。
- 检查完整的功能变更和验证证据。
- 创建筛选功能 PR。
- 审查后才启用 Agent Merge，并确认 PR 已合并。

## 场景

在筛选功能开发过程中，你使用 Copilot 规划、实现并验证了一项功能。Tailspin Toys 现在希望自动化 PR 剩余工作，同时让开发者掌控合并授权。

## 了解 Agent Merge

**Agent Merge** 会自动处理合并 pull request 所需的后续工作。启用后，Copilot 会处理阻止 PR 合并的问题——修复失败的持续集成（CI）检查、回复审查意见，以及在需要时执行变基——然后在存储库允许的情况下启用 GitHub 自动合并。

到目前为止，你都是自行选择 **Merge pull request**。Agent Merge 可以代为处理这项工作。启用 Agent Merge 前，请先审查变更并确认已准备就绪。

## 使用 Agent Merge 管理 PR

代码已全部完成，接下来一起审查、创建 PR，并让 Agent Merge 管理后续流程。

1. 返回 Codespace。
2. 输入 `/agent` 打开智能体对话框。
3. 从选项列表中选择 **Default**，然后按 <kbd>Enter</kbd>。
4. 使用命令 `/pr create` 创建新的 PR。
5. 使用 `/pr agentmerge` 启用 Agent Merge。
6. Copilot 会监控 PR 的持续集成流程。所有检查成功后，它会执行合并。
7. 确认 Copilot 显示了类似“PR #14 was squash-merged successfully.”的消息。

> [!IMPORTANT]
> Agent Merge 不会绕过必需的审批、分支保护、合并队列、存储库设置或权限要求。如果合并受阻，请查看报告的原因；在存储库允许的情况下，完成审查后再手动合并。

## 总结和后续步骤

你已自动化开发流程中的多个环节，包括生成代码、测试和验证代码，以及管理 pull request。你：

- 了解了 Agent Merge 以及它如何自动管理合并生命周期。
- 检查了完整的功能变更和验证证据。
- 创建了筛选功能 PR。
- 仅在审查后启用了 Agent Merge，并确认 PR 已合并。

接下来，探索更多实用的 [Copilot CLI 斜杠命令][next-lesson]，用于管理上下文、模型、共享和可选的云端委派。

## 资源

- [使用 Copilot CLI 管理 pull request][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
