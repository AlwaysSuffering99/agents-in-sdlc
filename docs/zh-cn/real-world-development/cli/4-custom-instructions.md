---
title: "练习 4 - 使用自定义说明指导 Copilot"
description: "了解存储库说明，添加文档标准，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，就应让 Copilot 能够获取相关指导。[说明文件][instruction-files]不仅描述想要什么代码，也描述代码应如何组织。现在已经完成筛选功能，接下来将探索 Copilot 使用的说明、添加文档标准，并将其应用于代码。

在本节中，你将：

- 了解存储库说明和按路径限定范围的说明文件如何提供给智能体。
- 更新说明文件，确保遵循编码标准。
- 查看说明文件对代码的影响。

## 场景

和优秀的开发团队一样，Tailspin Toys 也有一套开发实践准则和要求，包括：

- 注释应解释意图和不明显的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明其用途、参数和返回值；如有可注入的 `db` 参数，也应予以说明。
- 可复用的 Astro 组件应说明其 `Props` 契约；相关代码更改时，注释也应保持最新。
- 应保留现有格式和 lint 指导。

使用说明文件，可以确保 Copilot 获取正确的信息，并按照这些实践要求完成任务。

## 说明文件

自定义说明可为 Copilot 提供上下文和偏好，帮助它理解编码风格和需求。可以指定编码约定、库以及希望加入的注释类型，从而获得更相关的建议和代码片段。说明可以适用于整个存储库，也可以限定于特定类型的文件，作为任务级上下文。

说明文件分为两类：

- `.github/copilot-instructions.md`：面向整个存储库的单个说明文件，会随该存储库的**每个**请求发送给 Copilot。应在其中编写适用于大多数请求的项目级信息。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指导的说明文件。

> [!NOTE]
> 其他说明格式及其支持情况会因环境而异。依赖特定格式前，请参阅[自定义说明支持参考][custom-instructions-support]。

## 浏览本项目中的自定义说明文件

入门项目已经包含一些说明文件。先查看现有文件，再修改内容，以便观察影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（而不是终端）中打开 `.github/copilot-instructions.md`。
3. 浏览文件，了解项目简介和编码指导。这些说明适用于与 Copilot 的所有交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。这里有针对 Astro 文件、Drizzle 数据层、测试等内容的说明。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段——它设置一个 glob，用来决定说明适用的文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，查看其中指向其他说明文件和现有项目文件的链接。较大的说明集可以拆分为较小、可复用的文件，并链接到可供 Copilot 参考的示例。

## 更新说明文件以符合团队指导

现有文件已经很好地展示了如何组织说明。现在修改核心 `copilot-instructions.md`，要求新生成的 TypeScript 代码包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，约在第 35 行。
2. 在该部分最后添加以下条目：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存。

## 使用更新后的指导

Copilot CLI 会在对话开始时加载存储库说明。保存更新后，退出并恢复筛选功能对话，这样 Copilot 就能在保留功能上下文的同时加载新指导。

1. 如果筛选功能对话仍处于打开状态，输入 `/exit` 关闭。Copilot CLI 会自动保存对话。
2. 在存储库根目录的 `game-filters-cli` 分支上，恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，请选择筛选功能对话，并确认检出的是 `game-filters-cli` 分支。
3. 请 Copilot 按照更新后的指导修改代码：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`，检查已更改的 TypeScript 文件。注意新生成的 TSDoc 注释，并确认其准确说明了代码。

此时，helper 文件可能会以类似以下注释块的内容开头：

```typescript
/**
 * Tailspin Toys Crowd Funding 平台的 publisher 数据访问辅助函数。
 * 提供从数据库检索 publisher 信息的函数。
 */
```

生成的函数也会包含类似以下内容的 TSDoc 注释：

```typescript
/**
 * 返回所有 publisher 的列表，包含其 id 和 name。
 *
 * @param db - Drizzle 数据库客户端。
 * @returns 一个 Promise，解析为 publisher 对象数组。
 */
```

## 总结和后续步骤

你已了解 Copilot 如何读取项目中的说明文件，并应用了一项新的标准。具体来说，你：

- 了解了存储库说明和按路径限定范围的说明文件如何提供给智能体。
- 更新了说明文件，确保遵循编码标准。
- 查看了说明文件对代码的影响。

下一步，通过[自定义并运行可复用的质量检查技能][next-lesson]，确保 lint 和测试能够一致地运行。

## 资源

- [为 Copilot CLI 添加自定义说明][instruction-files]
- [自定义说明支持][custom-instructions-support]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [Awesome Copilot——说明文件及其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
