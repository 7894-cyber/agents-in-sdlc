---
title: "第 4 课 - 使用自定义说明引导 Copilot"
description: "查看存储库说明、添加文档标准，并将其应用于筛选功能代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，应确保 Copilot 能获取相应指导。[说明文件][instruction-files]不仅说明希望生成什么代码，也说明代码应该如何组织。筛选功能已经完成，现在将查看 Copilot 使用的说明、添加文档标准，并将它应用到代码中。

本课将了解存储库说明和按路径限定范围的说明文件如何提供给智能体，更新说明以确保遵循编码标准，并观察说明文件对代码的影响。

## 场景

Tailspin Toys 有一套开发实践准则和要求，包括：

- 注释应解释意图和不明显的决策，而不是复述代码；
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明用途、参数和返回值（包括其中可注入的 `db` 参数）；
- 可复用 Astro 组件应说明其 `Props` 接口，相关代码更改时应同步更新注释；
- 保留现有格式和 lint 指南。

使用说明文件可以确保 Copilot 获取正确的信息，并遵循这些实践要求完成任务。

## 说明文件

自定义说明可为 Copilot 提供上下文和偏好，帮助它理解编码风格和需求。`.github/copilot-instructions.md` 是每次请求都会发送给 Copilot 的全库说明文件；`.github/instructions/*.instructions.md` 则为特定语言、文件类型或任务提供指导。

> [!NOTE]
> 其他说明格式及其支持情况因环境而异。依赖某种格式前，请查看[自定义说明支持参考][custom-instructions-support]。

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 浏览本项目中的自定义说明文件

模板项目已包含一组说明文件。先查看它们，再进行更改，以便观察影响：

1. 返回 Codespace，在 Codespaces 编辑器（不是终端）中打开 `.github/copilot-instructions.md`。
2. 浏览项目简介和编码指导。这些说明适用于本存储库中与 Copilot 的每次交互。
3. 打开 `.github/instructions` 文件夹，查看适用于 Astro 文件、Drizzle 数据层、测试等内容的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`，查看顶部的 `applyTo` 字段；它通过 glob 指定说明适用的文件。
5. 打开 `.github/instructions/drizzle.instructions.md`，查看指向其他说明文件和项目现有文件的链接。这样可以将较大的说明集拆分成更小、可复用的文件，并提供可参考的示例。

## 更新说明以符合团队指导

现有说明是不错的起点，但仍缺少对 TypeScript 新代码添加 TSDoc 注释的要求。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分（应在第 35 行附近）。
2. 在该部分末尾添加以下项目符号：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存。

## 使用更新后的指导

Copilot CLI 会在对话启动时加载存储库说明。保存更新后，退出并恢复筛选功能对话，让 Copilot 在保留功能上下文的同时加载新指导。

1. 如果筛选功能对话仍打开，输入 `/exit` 关闭。Copilot CLI 会自动保存对话。
2. 在存储库根目录的 `game-filters-cli` 分支中恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，选择筛选功能对话，并确认检出的是 `game-filters-cli` 分支。
3. 请 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff` 并查看更改的 TypeScript 文件。确认新增的 TSDoc 注释准确说明代码。

## 总结与后续步骤

你已了解 Copilot CLI 如何读取说明文件中的上下文，并将新的标准应用于功能代码。接下来，[自定义并运行可复用的 quality-checks 技能][next-lesson]，以一致的方式运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义说明][instruction-files]
- [自定义说明支持][custom-instructions-support]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [Awesome Copilot：说明文件及其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
