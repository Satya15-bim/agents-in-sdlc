---
title: "第 4 课 - 使用自定义说明引导 Copilot"
description: "探索存储库说明，添加文档标准，并将其应用到筛选功能代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果某项任务需要以特定方式完成，应确保 Copilot 能获取相应指导。[说明文件][instruction-files]不仅能描述你想要*什么*代码，还能说明代码应当*如何*组织。完成筛选功能后，现在可以了解 Copilot 使用的说明、添加文档标准，并将其应用到代码中。

本课将：

- 了解存储库说明和按路径限定范围的说明文件如何提供给智能体。
- 更新说明文件，确保遵循编码标准。
- 了解说明文件对代码的影响。

## 场景

与优秀的开发团队一样，Tailspin Toys 也有一套开发实践准则和要求，包括：

- 注释应解释意图和不明显的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明其用途、参数和返回值；如果有可注入的 `db` 参数，也要说明。
- 可复用的 Astro 组件应说明其 `Props` 接口；相关代码更改时，注释也应保持最新。
- 保留现有格式和 lint 指南。

通过说明文件，可以确保 Copilot 获取正确的信息，并按照这些实践要求完成任务。

## 说明文件

自定义说明可向 Copilot 提供上下文和偏好，帮助它理解编码风格和需求。你可以指定编码约定、库以及注释规范等偏好，从而引导 Copilot 提供更相关的建议和代码片段。说明既可以适用于整个存储库，也可以针对特定文件类型，为任务提供上下文。

说明文件分为两类：

- `.github/copilot-instructions.md`：这是一个针对该存储库中**每个**请求都会发送给 Copilot 的说明文件。它应包含大多数请求都适用的项目级信息。
- `.github/instructions/*.instructions.md`：这些文件为特定语言、文件类型或任务提供指导。

> [!NOTE]
> 不同环境支持的其他说明格式可能有所不同。依赖特定格式前，请查阅[自定义说明支持参考][custom-instructions-support]。

## 探索本项目中的自定义说明文件

起始项目已包含一组说明文件。先查看现有文件，再进行更改，以便观察其影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（不是终端）中打开 `.github/copilot-instructions.md`。
3. 浏览文件，了解其中的项目简介和编码指导。此存储库中与 Copilot 的每次交互都会应用这些说明。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。这里包括针对 Astro 文件、Drizzle 数据层、测试等内容的说明。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它使用 glob 模式指定这些说明适用于哪些文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，查看其中指向其他说明文件和现有项目文件的链接。这样可以将较大的说明集拆分成较小、可复用的文件，并为 Copilot 提供参考示例。

## 按团队指导更新说明文件

现有文件是不错的起点，但仍缺少一些内容。现在修改核心文件 `copilot-instructions.md`，确保新生成的 TypeScript 代码包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，约在第 35 行。
2. 在该部分末尾添加以下项目：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存！

## 使用更新后的指导

Copilot CLI 会在对话开始时加载存储库说明。保存更新后的说明后，退出并恢复筛选功能对话，让 Copilot 在保留功能上下文的同时加载新指导。

1. 如果筛选功能对话仍处于打开状态，请输入 `/exit` 将其关闭。Copilot CLI 会自动保存对话。
2. 在存储库根目录的 `game-filters-cli` 分支上恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，请选择筛选功能对话，并确认当前检出的是 `game-filters-cli` 分支。
3. 要求 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`，审查更改过的 TypeScript 文件。注意新添加的 TSDoc 注释，并确认它们准确说明了代码。

## 总结和后续步骤

你已了解 Copilot CLI 如何从说明文件获取上下文，并将新的标准应用到功能中。具体来说，你：

- 了解存储库说明和按路径限定范围的说明文件如何提供给智能体。
- 更新了说明文件，确保遵循编码标准。
- 观察了说明文件对代码的影响。

接下来，[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保以一致的方式运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义说明][instruction-files]
- [自定义说明支持][custom-instructions-support]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [Awesome Copilot — 说明文件和其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
