# LangChain 代码学习计划

> 本文档用于指导阅读 `langchain-ai/langchain` 仓库源码。重点聚焦「当前仍在积极维护、代表未来方向」的模块,跳过已冻结的 legacy 代码。

## 一、先搞清楚哪些代码还值得读

仓库里并非所有目录都有同等学习价值。先做一次裁剪:

| 路径 | 状态 | 学习价值 |
|---|---|---|
| `libs/core/` (`langchain-core` 1.3.x) | 积极维护,基础抽象层 | ⭐⭐⭐⭐⭐ 必读 |
| `libs/langchain_v1/` (`langchain` 1.2.x) | 积极维护,主包 | ⭐⭐⭐⭐⭐ 必读 |
| `libs/partners/openai` · `anthropic` | 积极维护,一线集成 | ⭐⭐⭐⭐ 选读 |
| `libs/partners/*` (其余) | 维护中 | ⭐⭐ 用到再读 |
| `libs/model-profiles/` | 模型能力元数据 | ⭐⭐⭐ 值得通读 |
| `libs/standard-tests/` | 合作方集成测试规范 | ⭐⭐⭐ 贡献前必读 |
| `libs/text-splitters/` | 工具包,相对独立 | ⭐⭐ 按需 |
| `libs/langchain/` (`langchain-classic`) | **legacy, 不再加新特性** | ⭐ 除非维护旧项目,否则**跳过** |

> CLAUDE.md 原文:`libs/langchain/` = `langchain-classic` (legacy, no new features);`libs/langchain_v1/` = actively maintained `langchain` package。不要把时间浪费在 classic 上。

另外一个关键认知:`langchain_v1` 的 agent 是**构建在 `langgraph` 之上**的。`libs/langchain_v1/pyproject.toml` 里声明了 `langgraph>=1.1.5,<1.2.0`。要真正理解 agent 执行模型,必须同时学 `langgraph` 的 `StateGraph` / `Command` / `Runtime`。

---

## 二、学习路线图(按依赖顺序)

```
Phase 1: Core 基础层
    │
    ├── Runnables (组合原语)
    ├── Messages / Content Blocks (标准化多模态 I/O)
    ├── Language Models 抽象 (BaseChatModel)
    └── Tools 抽象
         │
         ▼
Phase 2: langgraph 执行模型 (外部依赖但必学)
    │
    └── StateGraph · Runtime · Command · ToolNode
         │
         ▼
Phase 3: langchain_v1 Agent + Middleware
    │
    ├── create_agent (factory.py)
    ├── Middleware 协议与 hook 体系
    ├── 内置 middleware(summarization, PII, HITL, shell, ...)
    └── Structured output 策略
         │
         ▼
Phase 4: Partner 集成层
    │
    ├── OpenAI / Anthropic chat_models 实现
    ├── Provider 特定的 middleware(prompt caching, bash, ...)
    └── Block translators (provider ↔ 标准 content blocks)
         │
         ▼
Phase 5: 周边(Model Profiles, Standard Tests, CI)
```

---

## 三、分阶段详细清单

### Phase 1 — `langchain-core` 基础层

目标:把「一切都是 `Runnable`」和「消息是 content blocks 列表」两件事彻底吃透。

**必读文件**

1. `libs/core/langchain_core/runnables/base.py` (~6300 行)
   - 重点:`Runnable` 协议、`RunnableSequence`、`RunnableParallel`、`RunnableLambda`
   - 次要:`RunnableBinding`、`RunnableEach`
   - 读法建议:**不要从头读**。先读类 docstring 和 `invoke/ainvoke/stream/astream/batch` 的签名,理解同步/异步/批量/流式四套 API 的对偶性,再按需深入。

2. `libs/core/langchain_core/runnables/` 下的辅助模块
   - `config.py`:`RunnableConfig` 以及 tracing / tag 注入
   - `fallbacks.py`、`retry.py`、`branch.py`、`router.py`:组合模式的经典范例
   - `graph.py` + `graph_mermaid.py`:如何把 runnable 图渲染成 Mermaid(日常调试用得上)

3. `libs/core/langchain_core/messages/content.py` (~1500 行)
   - 重点:**Content Block 的 TypedDict 体系**(`TextContentBlock`、`ImageContentBlock`、`ToolCallContentBlock`、`NonStandardContentBlock`)
   - 关键理念:跨 provider 统一的「多模态块序列」,provider 字段塞 `extras`
   - PEP 728 相关注释里隐含了未来演进方向

4. `libs/core/langchain_core/messages/ai.py`、`tool.py`、`human.py`、`system.py`
   - 读法:只看类定义、字段、几个关键方法(`text`、`tool_calls`)

5. `libs/core/langchain_core/language_models/chat_models.py` (~1870 行)
   - 重点:`BaseChatModel` 的模板方法设计(`_generate` / `_agenerate` / `_stream` / `_astream`)
   - 结构化输出:`with_structured_output`
   - 工具绑定:`bind_tools`
   - 这是所有 partner chat_model 的父类,看懂它才能看懂 OpenAI / Anthropic 的实现

6. `libs/core/langchain_core/language_models/model_profile.py`
   - 和 `libs/model-profiles/` 配合使用,决定某个模型支持哪些能力

7. `libs/core/langchain_core/tools/base.py` + `convert.py`
   - `BaseTool`、`StructuredTool`、`@tool` 装饰器
   - `convert.py`:Python 函数 → tool schema 的推导过程

**练习题**(自测是否读懂)

- [ ] 能手写一个 `Runnable`,支持 invoke/stream 两套 API
- [ ] 能解释 `RunnableConfig` 里 `callbacks` / `tags` / `metadata` 的传播规则
- [ ] 能说出 `AIMessage.content` 当 provider 返回纯文本 vs 带 tool_call 时的 content block 差异
- [ ] 能讲清 `BaseChatModel._generate` 和 `invoke` 之间的调用链

---

### Phase 2 — LangGraph 执行模型(外部依赖,但 create_agent 的底座)

因为 `langchain_v1.agents.factory` 里大量用到 `StateGraph`、`Command`、`Send`、`ToolNode`、`Runtime`,跳过 langgraph 基本没法读懂 factory。

**建议顺序**

1. 先读官方概念文档:`StateGraph`、`Node`、`Edge`、`reducer`(`add_messages`)
2. 读 `langgraph.prebuilt.tool_node.ToolNode` 源码,理解工具执行和错误处理
3. 读 `langgraph.runtime.Runtime`,理解运行时上下文注入
4. 理解 `Command` 对象:它是 middleware 与 graph 之间最重要的通信原语

不需要一次读完整个 langgraph 仓库,只要能回答:「给定一个 `AgentState`,`create_agent` 生成的 graph 里每个节点接收/返回什么」即可。

---

### Phase 3 — `langchain_v1` Agent + Middleware(本仓库的核心创新)

这是整个仓库最值得学习的部分。v1 的核心架构创新就是**用 middleware 替代了 v0 的 AgentExecutor**,类似 Express.js / Starlette 的中间件栈,但作用于 LLM agent 的每一步。

**入口与核心**

1. `libs/langchain_v1/langchain/agents/factory.py` (~1900 行)
   - `create_agent()` 是对外 API
   - 内部:把用户传入的 middleware 列表组合成 langgraph `StateGraph`
   - 重点读:
     - middleware 的 6 个 hook 是怎么被 `StateGraph` 节点化的
     - `wrap_model_call` / `wrap_tool_call` 的「洋葱圈」合成逻辑
     - 结构化输出是如何和 tool-calling 共存的

2. `libs/langchain_v1/langchain/agents/middleware/types.py` (~2050 行)
   - `AgentMiddleware` 基类、`AgentState` TypedDict
   - 六大 hook:
     - `before_agent` / `after_agent`(整个 agent 运行前后)
     - `before_model` / `after_model`(每次模型调用前后)
     - `wrap_model_call` / `wrap_tool_call`(洋葱圈包装)
     - `dynamic_prompt`(动态生成 system prompt)
   - `ModelRequest` / `ModelResponse` / `ToolCallRequest`:middleware 可以改写的数据结构
   - `hook_config`、`JumpTo`:让 middleware 能跳转 graph 中的其它节点

3. `libs/langchain_v1/langchain/agents/structured_output.py`
   - 四种策略:`AutoStrategy`、`ToolStrategy`、`ProviderStrategy`、`ProviderStrategyBinding`
   - 理解「用 tool call 冒充 structured output」和「用 provider 原生 structured output」的取舍

**内置 middleware(选读,每个都是一个独立模式)**

`libs/langchain_v1/langchain/agents/middleware/` 下文件,按推荐阅读顺序:

| 文件 | 学什么 |
|---|---|
| `summarization.py` | 长对话上下文压缩。DEFAULT_SUMMARY_PROMPT 本身是个很好的范本 |
| `context_editing.py` (`ClearToolUsesEdit`) | 如何"擦除"旧的 tool 结果以省 token |
| `human_in_the_loop.py` | 如何通过 `interrupt` 把 graph 挂起等待人类审批 |
| `pii.py` | 正则 + detectors + middleware 合成的一种组合拳 |
| `model_fallback.py` + `model_retry.py` | 模型级降级/重试策略 |
| `model_call_limit.py` + `tool_call_limit.py` | 用计数器做「预算」控制 |
| `tool_selection.py` (`LLMToolSelectorMiddleware`) | 用小模型先挑 tool 子集再给大模型 |
| `tool_emulator.py` (`LLMToolEmulator`) | 用 LLM 模拟 tool 输出,用于测试/离线 |
| `shell_tool.py` | 沙箱策略(Host / Docker / CodexSandbox)+ Redaction 规则 |
| `todo.py` | 把 todo list 作为 agent 工作记忆 |
| `file_search.py` (`FilesystemFileSearchMiddleware`) | 文件系统语义检索 |
| `tool_retry.py` | 工具级重试 |

**内部实现细节(选读,对理解 factory 有帮助)**

- `_execution.py` — middleware 栈的实际执行顺序
- `_retry.py` — 重试抽象
- `_redaction.py` — redaction 规则的数据结构

**练习题**

- [ ] 写一个 `LoggingMiddleware`,打印每次 `ModelRequest` / `ModelResponse`
- [ ] 写一个 `BudgetMiddleware`,同时限制 model 调用次数 + 估算美元成本
- [ ] 读完 `factory.py` 后,能画出 `create_agent(model, tools, middleware=[...])` 生成的 StateGraph 拓扑

---

### Phase 4 — Partner 集成层(按需)

**OpenAI**(`libs/partners/openai/langchain_openai/`)

1. `chat_models/base.py` — 看它是怎么实现 `BaseChatModel` 的模板方法
2. `chat_models/` 下的 Responses API 支持(新 API,值得关注)
3. `middleware/openai_moderation.py` — provider 特定 middleware 的范例

**Anthropic**(`libs/partners/anthropic/langchain_anthropic/`)

1. `chat_models.py` — 看 tool_use / tool_result 如何在 content blocks 和 Anthropic API 之间转换
2. `middleware/prompt_caching.py` — Anthropic prompt caching 的 middleware 实现,是理解「如何写 provider 特定优化」的最佳范本
3. `middleware/bash.py`、`file_search.py`、`anthropic_tools.py` — Claude 特有能力的暴露方式

**Block Translators**(关键但容易被忽略)

`libs/core/langchain_core/messages/block_translators/` 下每个 provider 一个文件:
- `openai.py`、`anthropic.py`、`google_genai.py`、`google_vertexai.py`、`bedrock*.py`、`groq.py`
- 这些文件负责「标准 content block ↔ provider API schema」的双向翻译
- 读一两个就足够理解模式,之后遇到集成 bug 时再去对应文件定位

---

### Phase 5 — 周边基础设施

**Model Profiles**(`libs/model-profiles/`)

- 读 `README.md` 和 `langchain_model_profiles/` 下的入口
- 理解 `profile_augmentations.toml` 的作用
- 这是"capability flags(supports_tool_calling, context_window, ...)"的单一真相源

**Standard Tests**(`libs/standard-tests/`)

- 如果打算给 partner 贡献代码或自己写集成,必读
- 看 `langchain_tests/` 下的 mixin,理解「合规」一个 chat_model 需要通过哪些测试

**CI/CD**(`.github/workflows/`)

- `check_diffs.yml` — 改动检测 + 动态 job 矩阵
- `_release.yml` — 手动触发的发布流程
- `pr_lint.yml` — Conventional Commits 的 scope 白名单(贡献 PR 前必看)

不需要读代码,理解工作流即可。

---

## 四、建议的时间分配与顺序

如果时间有限,**最小必读集**是这几块(按顺序):

1. `libs/core/langchain_core/runnables/base.py` 的 `Runnable` 接口定义
2. `libs/core/langchain_core/messages/content.py` 的 content block 体系
3. `libs/core/langchain_core/language_models/chat_models.py` 的 `BaseChatModel`
4. `libs/langchain_v1/langchain/agents/middleware/types.py` 的 `AgentMiddleware` / hooks
5. `libs/langchain_v1/langchain/agents/factory.py` 的 `create_agent`
6. 任选一个内置 middleware(推荐 `summarization.py`)完整读一遍

读完这 6 个文件,基本能独立写出自定义 middleware 和完整 agent。

时间充裕的话,按 Phase 1 → 5 顺序推进即可。

---

## 五、阅读时的一些注意事项

1. **永远先看 `__init__.py`**:`libs/langchain_v1/langchain/agents/middleware/__init__.py` 这样的文件把对外暴露面列得一清二楚,能帮你判断哪些是公开 API、哪些是内部实现(`_` 开头)。

2. **跟着类型提示走**:这个仓库的类型注解非常严格(`pyproject.toml` 里 mypy 开得很紧),`TypedDict` / `Generic` / `TypeVar` 用得多。配合 IDE 的"跳转定义"比纯文本阅读高效 10 倍。

3. **读测试找用法**:每个包都有 `tests/unit_tests/`,想知道某个 middleware 怎么用,直接看对应测试文件往往最快。

4. **区分 v0 和 v1**:仓库里`langchain/` 是 legacy v0,`langchain_v1/` 是 v1。v0 里的 `AgentExecutor` / `Chain` 等概念已**不再是**学习重点,如果你在网上搜到的教程用 `AgentExecutor`,说明它是 pre-middleware 时代的写法。

5. **langgraph 是前置依赖,不是可选项**:如果不懂 `StateGraph`,`factory.py` 会非常难读。允许自己先花几小时在 langgraph 官方文档上。

---

## 六、学习产出建议

每完成一个 Phase,建议以以下形式沉淀:

- Phase 1:画一张 Runnable 组合 / Message content block 的脑图
- Phase 2:手写一个最小 langgraph StateGraph,跑通一轮 tool call
- Phase 3:自己实现一个非平凡的 middleware(推荐:按 token 预算提前截断对话)
- Phase 4:选一个 provider,写一个自定义 content block translator
- Phase 5:跑通 `libs/standard-tests/` 针对某个 partner 的 test suite

以上产出比"读完了"更能说明真的学会了。
