# AGENTS.md

## 项目概述

EMI (Memory Evolution Intelligence) — 基于概念化图谱的记忆进化智能系统设计文档仓库。当前为纯设计/文档阶段，无代码实现。

核心架构：Encoder-Inferencer-Mutator 三体协作，事实中心化模型（Fact 节点为枢纽），两步 Prompt Pipeline（语义标准化 → 概念关系提取）。

## 仓库结构

- `README.md` — 主设计文档（提示词架构、记忆层次、双路检索、降级策略、竞品分析、进度清单）
- `*.docx` — 外部参考文档（与本项目无关的业务文档）
- `ai_docs/business_logic/` — README 中引用的完整业务逻辑文档目录（当前未提交到本仓库）

## 约定

- 文档语言：中文
- 文档格式：GitHub-flavored Markdown，大量使用表格做结构化对比
- 概念类型代码：s/g/t/l/f/r；关系类型代码：11-16（见 README）
- 关键字段：事实的 `m`（情态）和 `p`（极性）；p 描述事实内容真假而非言语行为有无

## 工作方式

- 修改设计文档时保持与 README 中既有术语、表格风格一致
- 无构建/测试/lint 命令（纯文档仓库）
- 提交前确认不引入密钥或敏感信息
