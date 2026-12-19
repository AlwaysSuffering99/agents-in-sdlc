---
title: "练习 12 - 使用 GitHub Pages 部署网站"
description: "使用 GitHub Copilot 应用配置 Pages 工作流、审查 pull request，并验证 Space Quiz 是否已上线。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

使用 GitHub Pages 部署 Space Quiz，让所有人都能访问。Copilot 可以准备工作流并引导部署，但仍需自行审查变更并确认网站已上线。

在本节中，你将：

- 请 Copilot 配置 GitHub Pages 部署。
- 在合并前审查工作流和 pull request。
- 跟进部署并验证已发布的网站。

## 场景

Space Quiz 已经存放在 GitHub 存储库中，但其他人还需要一种简单的方式来试用它。使用 GitHub Pages 发布这个单文件网站，无需添加服务器或运行时依赖，即可通过公共 URL 访问。

## 请 Copilot 准备部署

> [!WARNING]
> 创建 pull request 可能会提交并推送代码。发送此提示前，请检查审批设置和目标存储库。如果选择了 **Approve all**，不要指望系统会再次要求确认。

在 `space-quiz` 的 Copilot 应用会话中，发送以下提示：

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## 审查工作流和 pull request

1. 确认只有在存储库中尚无 README 时才会添加 README。
2. 审查 pull request 中的变更，包括工作流的构建和部署步骤、触发条件及权限。
3. 确认工作流从默认分支部署，而不是从尚未合并的 pull request 部署。
4. 如需修正，请提出要求并审查更新后的差异。授权合并前，等待必需的 pull request 检查全部通过。

## 授权合并和部署

> [!WARNING]
> 以下提示授权智能体合并已审查的 pull request、更改存储库的 Pages 设置并发布网站。只有完成审查并确认存储库和 pull request 后，才能发送此提示。审批设置可能允许这些操作在没有再次确认的情况下执行。

将 `<PR_NUMBER>` 替换为已审查的 pull request 编号，然后单独发送以下提示：

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![三阶段示意图：已合并的 space-quiz pull request；成功运行的 GitHub Actions“Deploy website”工作流，其中包含“Build website”“Upload artifact”和“Deploy to Pages”步骤；以及已上线的 Space Quiz，网址为 yourname.github.io/space-quiz/。](../../../_images/first-steps-app-pages-deploy.svg)

## 验证部署

1. 跟进 GitHub Actions 部署运行，直到成功。
2. 打开报告中的 URL，确认 Space Quiz 已加载。

如果智能体无法启用 Pages 或合并 pull request，请按照它提供的具体说明操作。只有部署成功且网站已加载，才能视为任务完成。

## 总结和后续步骤

Space Quiz 现已作为实时网站发布，并且已亲自验证部署，而不是只依赖智能体的报告。继续学习[练习 13：审查与后续步骤][next-lesson]。

[next-lesson]: ../13-review/
