---
title: "第 9 课 - GitHub Copilot CLI 中的斜杠命令"
description: "探索管理上下文、选择模型、共享会话，以及可选云端委派的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

和其他 CLI 工具一样，GitHub Copilot CLI 提供许多斜杠命令，用于访问高级功能、后台信息和其他配置选项。你已经使用过 `/diff`、`/mcp`、`/skills`、`/agent` 和 `/pr`。本课将探索其他实用命令。

本课将使用 `/context` 和 `/compact` 查看上下文管理方式，使用 `/model` 浏览可用模型，了解如何用 `/share` 导出或共享会话，并探索用于并行工作、工作树和委派给云智能体的可选命令。

## 场景

核心 CLI 工作流已完成。现在了解其他功能：管理上下文、切换模型、共享会话，以及可选地将工作委派给 [Copilot 云智能体][about-cloud-agent]。

## 探索 Copilot CLI 上下文

处理大型或复杂任务时，可能会接近模型的最大上下文窗口。Copilot CLI 会在需要时自动压缩对话；也可以使用斜杠命令检查或手动压缩。

1. 返回 Codespace；如果 Copilot CLI 尚未打开，请从存储库根目录启动。
2. 输入：

   ```plaintext
   /context
   ```

3. 查看模型、当前 token 用量，以及系统说明、工具、消息和可用空间的分布。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context` 并比较结果。如果对话本来就很短，变化可能不明显。

> [!NOTE]
> Copilot CLI 会在上下文窗口即将填满时自动压缩。想自行决定时机可用 `/compact`；切换到无关任务并需要全新对话时，则使用 `/clear` 或 `/new`。

## 选择模型

不同模型各有优势，开发人员也有不同偏好。Copilot CLI 可以列出并选择要使用的模型。

1. 输入：

   ```plaintext
   /model
   ```

2. 浏览可用模型及其用量信息。
3. 保留当前模型、选择其他模型，或按 <kbd>Esc</kbd> 关闭列表。

## 共享会话

团队成员共享经验有助于共同提升 AI 工具的使用水平。`/share` 命令可以将会话导出为 Markdown 或 HTML 文件、创建可共享链接，或发布 GitHub gist。

1. 输入 `/help`，查看当前安装版本中 `/share` 的选项。
2. 若要共享会话，请选择合适的目标，例如 `/share file` 可导出本地 Markdown 文件。
3. 将导出的内容发送给他人或公开发布前，先进行审查。会话导出可能包含提示、回复和项目细节。

发布链接或 gist 是可选的。不要公开团队不打算共享的存储库或对话内容。

## 可选：扩展并行工作或委派任务

核心研讨会已经完成。Copilot CLI 还提供适用于较大任务的命令：

- `/fleet` 可将独立子任务分配给子智能体并行执行；
- `/worktree` 可为单独任务创建隔离的 Git 工作树；
- `/delegate` 可将任务交给 Copilot 云智能体异步处理，它可能会创建拉取请求。

这些命令是可选的，因为它们可能创建额外工作树或远程任务。尝试前先创建范围明确的新任务，并按常规流程审查结果。若要深入了解异步智能体工作，可继续学习[云智能体研讨会][cloud-workshop]。

## 总结与后续步骤

Copilot CLI 的斜杠命令可用于配置 CLI、共享会话和查看后台状态。本课中，你使用了 `/context` 和 `/compact`、浏览了可用模型、了解了 `/share`，并探索了用于并行工作、工作树和委派到云智能体的可选命令。

还有更多斜杠命令可供探索。接下来，[回顾已学内容][next-lesson]并了解后续学习方式。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 上下文管理][context-management]
- [关于 Copilot 云智能体][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
