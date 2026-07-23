# 附录：技术文档编写指令与原则

> **本文档目的**: 记录将业务逻辑文档重写为机器友好型技术设计文档的完整指令集，供未来维护和迭代参考。

---

## 一、重写指令 (Rewrite Instructions)

### 1.1 角色定义

```
Role: Vibe Coding AI Agent 架构师
Target Audience: AI Agent
Project Type: 重数据处理的 AI Agent 体系
Work Mode: 增量开发与重构
```

### 1.2 核心原则

| 原则 | 说明 |
|------|------|
| **去人类化** | 删除所有"背景介绍"、"设计心路历程"、"为什么这么做"的废话。只写 What, Where, How |
| **图表降维** | 表格→强类型伪代码(Pydantic/TypeScript/JSON Schema)；流程图→Mermaid状态图或 Step 1→Step 2 伪代码 |
| **精准文件路由** | 必须与真实代码库相对路径强绑定，区分"现有代码"和"需要修改/新增的代码" |
| **数据流为王** | 明确 Input Shape、Output Shape、异常兜底策略 |

### 1.3 输出结构 (强制)

```markdown
## 1. 🎯 模块定位
- 一句话定义
- 关联文件列表

## 2. 📦 数据契约与状态机
- 核心数据结构 (Pydantic模型)
- Agent状态定义 (TypedDict)

## 3. 🔄 核心数据流 / 执行图
- Mermaid状态图
- 步骤数据流转表
- 条件边路由逻辑

## 4. 🛠️ 增量重构指南
- 已有逻辑保留
- 目标修改点表格
- 依赖变更
- 关键算法伪代码

## 5. 🚫 严苛约束
- [DO NOT] 约束
- [MUST] 约束
```

---

## 二、信息提取原则

### 2.1 从业务逻辑文档提取

```
业务逻辑文档位置: ai_docs/business_logic/
技术规格文档位置: ai_docs/encoder/, ai_docs/TECHNICAL_DATA_SPEC.md

提取优先级:
1. 业务逻辑文档 (最新、最准确)
2. 技术规格文档 (验证和补充)
3. 旧技术文档 (仅作参考，以业务逻辑为准)
```

### 2.2 关键信息映射

| 业务逻辑内容 | 技术文档对应位置 |
|--------------|------------------|
| 流程图/步骤描述 | §3 数据流/执行图 |
| 数据模型/JSON格式 | §2 数据契约 |
| 代码位置表格 | §1 关联文件 + §4 目标修改点 |
| 设计决策/原因 | 删除或简化为伪代码注释 |
| 约束/限制 | §5 严苛约束 |
| 开发计划(MVP/V1.0/V2.0) | §4 增量重构指南中标注阶段 |

---

## 三、伪代码编写规范

### 3.1 Python伪代码标准

```python
# 类型注解必须完整
async def function_name(
    param1: List[Concept],
    param2: Optional[Dict[str, Any]] = None
) -> Tuple[Node, List[Relationship]]:
    """
    函数级注释：说明核心职责
    
    Args:
        param1: 参数说明
        param2: 参数说明
    
    Returns:
        返回值说明
    
    严苛约束:
        - [DO NOT] 禁止做的事
        - [MUST] 必须做的事
    """
    # 函数内重要逻辑必须增加注释
    result = await sub_call()  # 说明这行代码的目的
    
    return result
```

### 3.2 数据模型定义标准

```python
class ModelName(BaseModel):
    """模型说明"""
    field_name: str                 # 字段说明
    optional_field: Optional[int]   # 可选字段说明
    default_field: int = 1          # 默认值说明
    complex_field: Dict[str, List[Concept]]  # 复杂类型说明
```

### 3.3 状态定义标准

```python
class StateName(TypedDict, total=False):
    """状态说明"""
    # === 输入层 ===
    input_field: str
    
    # === Node X 输出 ===
    node_output: Optional[SomeType]
    
    # === 错误处理 ===
    error_log: Optional[List[str]]
```

---

## 四、Mermaid图表规范

### 4.1 状态图 (StateDiagram)

```mermaid
stateDiagram-v2
    [*] --> Node1: 触发条件
    
    Node1: Node 1: 节点名称
    Node1 --> Node2: 输出数据
    
    Node2: Node 2: 节点名称
    Node2 --> Node3: 条件A
    Node2 --> Node4: 条件B
    
    Node3 --> [*]: 完成
    Node4 --> [*]: 终止
```

### 4.2 流程图 (FlowChart)

```mermaid
graph TD
    A[输入] --> B{判断}
    B -->|条件1| C[处理1]
    B -->|条件2| D[处理2]
    C --> E[输出]
    D --> E
```

---

## 五、约束标记规范

### 5.1 约束类型

```markdown
- `[DO NOT]` 绝不要... 以免...
- `[MUST]` 所有的... 必须...
- `[SHOULD]` 建议... 因为...
- `[NOTE]` 注意: ...
```

### 5.2 约束放置位置

| 约束范围 | 放置位置 |
|----------|----------|
| 全局系统级 | §5 严苛约束 |
| 函数/算法级 | 伪代码docstring中 |
| 特定修改点 | §4 目标修改点表格备注列 |

---

## 六、文件命名规范

```
格式: {序号}_{模块名}.md

示例:
- 01_system_overview.md      # 系统概览
- 02_encoder.md              # Encoder模块
- 02.5_encoder_config.md     # Encoder配置 (子模块)
- 03_inferencer.md           # Inferencer模块
- 04_mutator.md              # Mutator模块
- 05_data_schema.md          # 数据模式
- 06_document_update.md      # 文档更新
- 99_APPENDIX_xxx.md         # 附录

序号规则:
- 01-09: 核心模块
- 10-89: 扩展模块
- 90-99: 附录
```

---

## 七、质量检查清单

### 7.1 编写完成后检查

- [ ] 所有表格已转换为伪代码或Mermaid图
- [ ] 所有流程已转换为Step 1→Step 2格式
- [ ] 所有文件路径使用真实代码库相对路径
- [ ] 数据Input/Output Shape已明确
- [ ] 异常分支已标注
- [ ] [DO NOT]和[MUST]约束已列出
- [ ] 类型注解完整
- [ ] 函数级注释已添加

### 7.2 与业务逻辑文档对比检查

- [ ] 核心数据流无遗漏
- [ ] 关键约束无遗漏
- [ ] 代码位置映射准确
- [ ] 阈值/常量值一致
- [ ] 类型映射规则一致

---

## 八、迭代更新原则

### 8.1 何时更新

```
触发条件:
1. 业务逻辑文档更新
2. 代码实现与文档不一致
3. 发现文档遗漏或错误
4. 新增模块或功能
```

### 8.2 更新流程

```
1. 阅读最新业务逻辑文档
2. 识别变更点
3. 按本文档规范重写相关章节
4. 更新质量检查清单
5. 同步更新README.md导航
```

---

## 九、示例：从业务逻辑到技术文档

### 9.1 原始业务逻辑

```markdown
### 5.1 文档编码流程

**LangGraph 状态机流程图**：

       [START]
          │
          ▼
   ┌────────────────────────────────────────────────────────┐
   │ Node 1: 文档预处理与全局锚定 (Extract Skeleton & Anchor) │
   │ - 格式转换：PDF/图片 → Markdown                         │
   │ - 骨架提取：长文档提取首尾+大纲+加粗词                    │
   └────────────────────────────────────────────────────────┘
          │
          ▼
   ┌────────────────────────────────────────────────────────┐
   │ Node 2: 智能语义分块 (Semantic Chunking)                 │
   └────────────────────────────────────────────────────────┘
```

### 9.2 重写后技术文档

```markdown
## 3. 🔄 核心数据流 / 执行图

### 3.1 LangGraph StateGraph 流程

```mermaid
stateDiagram-v2
    [*] --> Node1: 文档输入
    
    Node1: Node 1: 预处理与全局锚定
    Node1 --> Node2: markdown, global_anchors
    
    Node2: Node 2: 智能语义分块
    Node2 --> [*]: chunks
```

### 3.2 节点数据流转

| Node | 输入 | 输出 | 核心转换 |
|------|------|------|----------|
| **Node 1** | doc_content, file_type | markdown, global_anchors | 文档标准化 → 骨架提取 → ChromaDB全局锚定 |
| **Node 2** | markdown | chunks | 按语义/章节切分 |
```

---

## 十、参考资源

- 业务逻辑文档: `ai_docs/business_logic/`
- 旧技术规格: `ai_docs/encoder/`, `ai_docs/TECHNICAL_DATA_SPEC.md`
- 本规范文档: `ai_docs/tech_design/99_APPENDIX_DOCUMENTATION_GUIDE.md`
