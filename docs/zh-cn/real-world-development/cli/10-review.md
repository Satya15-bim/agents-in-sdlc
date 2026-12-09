---
title: "第 10 课 - 回顾和后续步骤"
description: "回顾 Copilot CLI 工作流程、两个拉取请求、可复用的自定义配置和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已在 Tailspin Toys 的连续工作流程中使用 GitHub Copilot CLI。你：

- 准备了 Codespace、安装了 Copilot CLI、探索了项目，并找到了预置的筛选议题。
- 添加星级评分，在转发的浏览器中审查结果，并手动合并了第一个拉取请求（PR）。
- 从筛选议题开始，在计划模式中确定方案、在自动驾驶模式中实现，并在交互模式中审查。
- 使用自定义说明引导智能体，接着自定义现有的 `quality-checks` 技能，并用它运行单元测试、lint 和类型检查。
- 添加了 Playwright Model Context Protocol (MCP) 服务器，并在真实浏览器中体验筛选功能。
- 创建并选择质量保证（QA）自定义智能体，以评估需求、覆盖率、技能结果和浏览器证据。
- 审查了完整的筛选功能更改，并授权 Agent Merge 处理筛选功能 PR。
- 探索了用于上下文、模型、共享和可选云端委派的斜杠命令。

## 你交付的内容

本研讨会包含两个 PR 里程碑，每个里程碑都从更新后的 `main` 分支创建独立分支：

1. **星级评分**：在游戏卡片上显示已有的 `starRating` 和明确的未评分状态。
2. **筛选和质量工作流程**：实现筛选、更新说明并将其应用于功能、自定义 `quality-checks` 报告、创建 QA 配置文件，并添加相关测试。

从规划筛选功能到创建 PR，你始终使用同一段对话和同一分支。为简化研讨会，我们将这些工作合并为一个 PR。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、自己在浏览器中检查，以及通过 MCP 使用 Copilot 探索浏览器。`quality-checks` 技能运行单元测试、lint 和类型检查，并按新格式报告结果。QA 汇总这些结果，并在创建 PR 前审查需求和测试覆盖率。

添加的测试应弥补实际缺口；QA 运行后无需添加测试也可能完全正确。授权合并前，请审查代码和证据；代码更改后，应重新生成受影响的验证证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本研讨会中，你更新了说明、自定义了技能、创建了 QA 配置文件并配置了 MCP 服务器。可以在其他对话中复用这些配置，并根据团队需求调整。说明设定标准，技能描述可重复执行的任务，自定义智能体定义专用角色，MCP 服务器连接外部工具。应审查实际更改和工具结果，而不只是阅读智能体的总结。

根据任务选择**模式和模型**。使用**计划模式**先考虑实现方案，使用**交互模式**处理需要保持紧密反馈的更改，使用**自动驾驶模式**处理范围明确的任务。常规编辑可选择速度较快的模型；复杂工作则可选择能力更强的模型。

上下文和基础设施同样重要。清楚说明要构建*什么*、*为什么*构建以及*如何*实现，会显著影响输出。

## 更多可探索的功能

核心工作流程已经完成。还有一些值得了解的 CLI 功能：

- `/review`：要求代码审查智能体分析更改。
- `/rubber-duck`：讨论问题并获取另一种看法。
- `/fleet`：并行协调相互独立的子任务。
- `/worktree`：隔离单独的任务。
- `/delegate`：将任务发送给 Copilot 云智能体。

## 后续步骤

持续使用是提升工具使用能力的最佳方式！用 Copilot 编写生产代码、兴趣项目，或者多年来一直想做却尚未动手的小应用。与团队分享经验，也向团队成员学习。最后，继续探索文档。

如果想从终端扩展 Tailspin Toys，可以继续学习可选的 [Foundry Backer Concierge 系列][foundry]。若要比较其他环境，还可以探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app]或 [Copilot 云智能体研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
