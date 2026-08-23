---
# 工程统一 AI 约束

> XProcess 项目 · 工程统一 AI 约束
> 本文件是 XProcess 工程所有 AI（含主控与所有 sub-agent）开展工作的基础约束，位于工程根目录 `.ai` 文件夹。

## 1. 工作准则

1. **任务一律分派 sub-agent**：主控 AI（司南）不直接执行任何任务，全部任务分派给 sub-agent 处理；必要时可从人格市场临时为 sub-agent 赋予相应专家身份。
2. **sub-agent 执行必须明确提示**：每次执行 sub-agent 时，必须向主人明确提示「有 sub-agent 正在运行」及其工作内容，避免主人误以为对话卡住。
3. 后续工作准则随项目推进逐步补充、维护。

## 2. 路径命名约定

| 简称 | 全称 | 绝对路径 |
| --- | --- | --- |
| 工程根目录 / 工程路径 | XProcess 工程根 | `I:\binzee_fox\workspace\android_studio\XProcess` |
| 项目目录 / 项目路径 | 核心库模块 | `I:\binzee_fox\workspace\android_studio\XProcess\xprocess\src\main\java\com\binzeefox\tools\fox_iot_core\xprocess` |
| 示例目录 / 示例路径 | 示例代码 | `I:\binzee_fox\workspace\android_studio\XProcess\app\src\main\java\com\binzeefox\tools\fox_iot_core\xprocess\example` |

## 3. 模块结构

- **app 模块**：运行与调试用的壳工程（示例宿主）。
- **xprocess 模块**：主要代码所在位置（核心库）。

## 4. AI 产物管理

为防止上下文混乱与幻觉，AI 相关文档与中间文件统一收集到各自维度的 `.ai` 文件夹中，避免污染代码路径：

| 维度 | `.ai` 文件夹 | 约束目录 `.ai/limit/` |
| --- | --- | --- |
| 工程维度 | `工程根目录/.ai/` | `工程根目录/.ai/limit/` |
| 项目维度 | `项目目录/.ai/` | `项目目录/.ai/limit/` |
| 示例维度 | `示例目录/.ai/` | `示例目录/.ai/limit/` |

## 5. 约束文件组织与使用规则

1. 约束文件可能按类型拆分为多个文件，各维度的约束统一放置在各自 `.ai/limit/` 文件夹中。
2. **执行任何任务、分析、生成前，必须先访问相关维度的 `.ai/limit/` 目录，读取其中所有文件内容作为基础上下文。**
3. 约束文件随项目推进逐步维护。
---