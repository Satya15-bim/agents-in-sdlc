---
title: "第 3 课 - 智能体模式：计划和自动驾驶"
description: "使用计划模式商定方案，使用自动驾驶模式根据议题构建筛选功能，再通过交互模式审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们刚刚为项目添加了一项小功能。较大的更改则需要更可靠的流程。GitHub Copilot CLI 可以配合组织现有的工作流程，帮助我们以正确方式构建正确功能。本课将开启一系列课程，带你体验典型的智能体驱动开发流程：从议题出发创建功能，确保代码有效、功能符合预期，最终成功合并到项目中。

> [!NOTE]
> 后续功能工作将沿用同一段对话和同一分支。实际工作中，通常会按文件类型使用不同分支或 PR；此处为聚焦核心概念而简化流程。

本课将：

- 从 GitHub 议题开始一段新的 Copilot 对话。
- 在计划模式中明确需求。
- 使用自动驾驶模式实现新功能。
- 审查代码。
- 在转发的浏览器中手动验证功能。

继续实现此功能时，你还将更新存储库说明、自定义现有的 `quality-checks` 技能、添加 MCP 验证、创建 QA 智能体并创建功能 PR。

## 场景

Tailspin Toys 的目录不断扩大，访问者需要按类别和发行商筛选游戏。待办事项中的议题描述了这项功能，但在编写代码前，需要先商定一些细节，例如如何组合多个类别。你将使用计划模式确定这些决策，然后授权智能体在明确范围内使用自动驾驶模式实现功能。

## 背景

在开发流程中引入 AI 编码智能体不会改变基本原则，反而会让这些原则更加重要！大多数开发者遵循的流程大致如下：

1. 从已提交的议题开始，明确需要完成的工作。
2. 制定实现计划。
3. 编写并审查代码。
4. 运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求（PR）。
7. 代码通过审查且持续集成流程成功后，合并代码。

> [!NOTE]
> 具体流程会因团队和组织而异，但大多与上述流程相似。

遵循标准流程可以确保 AI 生成的代码符合既定要求，并像手写代码一样经过审查和验证。

## 对话模式

**对话模式**决定智能体可以自主执行多少工作。按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 可在不同模式间切换：

- **交互模式**：你与智能体协作。智能体提出更改建议，并等待你的输入后再继续。
- **计划模式**：智能体先创建计划，但不能编辑项目文件。
- **自动驾驶模式**：智能体自主编写代码、运行测试并反复迭代，直至任务完成。

先进入计划模式并审查计划，再使用自动驾驶模式实现计划。

## 从议题开始

开始筛选功能的工作前，返回 Codespace，确认存储库和终端已准备就绪。

1. 返回 Codespace。如果它已停止，请先重新启动。
2. 确认星级评分 PR 已合并。
3. 如果终端尚未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`，然后为筛选功能创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按两次 <kbd>Tab</kbd> 打开 **Issues** 选项卡。
7. 按 <kbd>A</kbd> 显示所有议题。
8. 使用方向键选中标题为 **Allow users to filter games by category and publisher** 的议题。
9. 按 <kbd>C</kbd> 将议题加入提示，然后返回 **Session** 选项卡。

请注意，提示现在会以 `#7`（或类似编号）开头。`#` 可将 GitHub 议题或拉取请求（PR）加入上下文。

## 规划筛选功能

规划能让你在交由 Copilot 处理前，先确定功能或任务的实现方式。对于复杂工作，花些时间规划总是值得的。现在切换到计划模式，让 Copilot 创建计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到计划模式。确认提示下方的模式指示器显示 **Plan**。
2. 在上一步加入的议题引用后输入以下提示：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 会开始制定计划：先探索项目，再确定最佳方案。

3. Copilot 可能会询问筛选功能的具体行为。根据你的偏好回答即可，没有唯一正确答案。
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 滚动查看并审查计划。
6. 要求 Copilot 修改任何不符合你决定的部分。

## 批准自动驾驶模式

计划已经编写并审查完毕，现在开始实现。使用自动驾驶模式，让 Copilot 执行计划。

自动驾驶模式允许 Copilot 反复处理问题，直至判断任务完成。

1. 选择 **Accept plan and build on autopilot (recommended)**，或当前版本中含义相同的选项。
2. 确认提示下方的模式指示器显示 **Autopilot**。
3. 观察 Copilot 按计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准计划后可能会立即开始实现，因此请先审查计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决设置问题，再将检查视为已完成。

## 审查并验证实现

与其他代码一样，生成的代码在合并前也需要审查。现在检查代码并运行网站，确认一切正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 进入交互模式。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff`，检查筛选功能实现和测试。
3. 对照议题和计划时确定的决策检查结果。
4. 完成代码审查后，按 <kbd>Esc</kbd> 退出差异视图。
5. 检查项目运行的检查结果，并要求 Copilot 解决失败项。

## 体验新功能

代码看起来没问题，但实际运行情况如何？像之前一样启动应用，通过 Codespaces 转发端口打开网站。

1. 要求 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 尝试按类别筛选、按发行商筛选，以及计划中商定的组合方式。
4. 确认重置和无结果时的行为符合议题要求和你的决定。
5. 返回 Codespace，并要求 Copilot 停止它启动的开发服务器。

## 总结和后续步骤

你已使用不同的对话模式构建并审查功能。本课中，你：

- 从 GitHub 议题开始了一段新的 Copilot 对话。
- 在计划模式中明确了需求。
- 使用自动驾驶模式实现了新功能。
- 审查了代码。
- 在转发的浏览器中手动验证了功能。

接下来，深入了解如何让代码遵循记录在案的实践，学习[使用自定义说明][next-lesson]。

## 资源

- [GitHub Copilot CLI 中的自动驾驶模式][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
