# OpenAI Agents SDK：让你的任务通过模型和工具持续执行

## 引入

今天分享的主题是 OpenAI Agents SDK 的运行机制：一个任务怎样通过模型和工具持续执行。

我们先从一次天气请求说起。

```mermaid
sequenceDiagram
    participant Person as 提问者
    participant Model as 大模型
    participant Weather as 实时天气服务
    Person->>Model: 上海现在下雨吗？
    Model->>Model: 理解问题
    Note over Model,Weather: 未接入实时天气服务<br/>训练数据无法确认此刻的天气
    Model-->>Person: 我无法确定上海现在是否下雨。
```

模型能理解问题，也能给出一个听起来合理的回答。但它没有查过实时天气——这个回答来自训练数据，或者只是根据问题生成的推测。**模型只知道训练数据里的世界；训练数据之外的信息，必须通过工具去取。**

在请求里加上一个 **get_weather** 工具声明后，模型能返回一条工具调用请求：“请查一下上海”。**到这一步，天气查到了吗？**

还没有。模型只给出了工具名和城市名；真正执行查询的是程序。查询结果还要交回模型，让它组织回答。第一轮，模型请求 `get_weather(上海)`，程序查出“晴”；第二轮，模型收到“晴”，回答“上海现在没下雨”。和刚才的推测不同，实际是晴天。把这几步写成简化的代码，就是一个循环。

**天气查询的执行循环**

```python
history = [用户的问题]

while True:
    response = await call_model(history, tools=[get_weather])

    if response.has_tool_calls:
        results = await execute_tools(response.tool_calls)
        history = append_tool_exchange(history, response, results)
    else:
        return response.final_output
```

像这样，程序调用模型，处理它的响应，再决定继续下一轮还是结束，这个循环叫 **Agent Loop**。在这个例子里，模型根据问题选择下一步，工具负责查询，程序把它们串起来，共同完成用户的目标。这就是一个最小形态的 **Agent 应用**。

不过，查一次天气，手写这几行就能看清主流程。换成外卖客服，顾客先问“我刚点的外卖到哪了？”，又说“那帮我取消吧”。这时，程序还得处理更多情况。

**外卖客服 · 从查单到取消**

```mermaid
flowchart TB
    subgraph QUERY["① 查询配送进度"]
        direction TB
        Q["顾客：我刚点的外卖到哪了？"] --> T["客服 Agent 请求查询"]
        T -->|"并行"| O["查订单状态"]
        T -->|"并行"| L["查骑手位置和预计送达时间"]
        O --> J["汇总两路结果"]
        L --> J
        J --> R{"有足够的信息吗？"}
        R -->|"信息齐全"| A["把查询结果交回模型，回复配送进度"]
        R -->|"部分查询失败或超时，可重试"| B["只重查失败项，限制重试次数"]
        B --> J
        R -->|"仍缺信息或重复请求达到上限"| C["说明已确认的进度和查不到的信息"]
    end

    subgraph HANDOFF["② 接着取消同一笔订单"]
        direction TB
        F["顾客：那帮我取消吧"] --> S["从对话历史找到刚才的订单"]
        S --> H["客服 Agent 将订单和上下文交给售后 Agent"]
        H --> V{"售后查订单状态与取消规则<br/>这笔订单可以取消吗？"}
        V -->|"不可取消"| X["说明原因，结束本次取消请求"]
        V -->|"可以取消"| P["保存订单与待执行的取消请求<br/>暂停并等待审批"]
    end

    subgraph APPROVAL["③ 审批后如何处理"]
        direction TB
        D{"收到什么审批结果？"}
        D -->|"尚未决定"| W["保持暂停"]
        D -->|"拒绝"| N["恢复运行，告知顾客订单保留"]
        D -->|"同意"| E["恢复运行，调用取消工具"]
        E --> K{"取消结果是否明确？"}
        K -->|"明确"| Y["向顾客反馈取消结果"]
        K -->|"超时，结果未知"| U["先查订单当前状态，再给出答复"]
    end

    A --> F
    C --> F
    P --> D

    classDef customer fill:#F4F6FA,stroke:#B2C0CF,color:#293E54
    classDef work fill:#EAF3FF,stroke:#7398C5,color:#1F426A
    classDef decision fill:#FFFFFF,stroke:#7398C5,color:#1F426A
    classDef approval fill:#FFF4E4,stroke:#C38A4F,color:#613E1D
    classDef fallback fill:#F6F7FA,stroke:#8996A8,stroke-dasharray:4 3,color:#43566B
    classDef outcome fill:#EDF6F1,stroke:#82A797,color:#244C3E

    class Q,F customer
    class T,O,L,J,S,H,E work
    class R,V,K decision
    class P,D,W approval
    class B,C,U fallback
    class A,X,N,Y outcome

    style QUERY fill:#F7FAFF,stroke:#B8CBE3,color:#274766
    style HANDOFF fill:#F7FAFF,stroke:#B8CBE3,color:#274766
    style APPROVAL fill:#FFFCF6,stroke:#D9BD96,color:#613E1D
    linkStyle default stroke:#65788C,stroke-width:1.4px
```

- **任务变长**：要记住多轮对话的历史；
- **能力变多**：要执行更多工具，甚至并行执行；
- **情况变复杂**：工具可能失败、超时，或者模型反复请求同一个工具；
- **参与方变多**：任务要交给另一个 Agent 继续；
- **操作有副作用**：修改订单这类操作，执行前需要审批。

这些需求各不相同，但落到实现上，循环里总有几步是重复的：准备输入、执行工具、回填结果、决定下一步。每加一种能力，手写循环就多一层分支；换一个业务，又要从头写一遍。**Agents SDK 的必要性就在这里：不是省几行代码，而是把每个 Agent 都要处理的循环逻辑统一收走，开发者只配置 Agent 和工具。** 从 LangChain（2022）、LangGraph（2024）到 OpenAI Agents SDK（2025），这些框架对任务执行过程的组织方式各有侧重。

围绕这个问题，这场分享分四部分展开。

听完后，你应该能说清三件事：

- Agent、模型、工具和 Runner 各自负责什么；
- 沿一次运行记录，指出模型请求、工具执行和结果回传发生在哪里；
- 解释任务为什么继续、交接、暂停、失败或结束。

这里的运行记录，指一次运行留下的模型响应、工具调用与输出、最终答复或待审批项。

## 分享路线

| 章节 | 主要内容 |
| --- | --- |
| **一、核心组件与运行架构** | 运行最小外卖客服示例，说明 Agent、模型、工具与 Runner 的职责；结合架构图讲清 Agent Loop 如何推进一轮，以及 RunResult 如何记录一次运行。 |
| **二、查单链路与源码** | 沿一次查单追踪模型请求、工具执行和结果回传，对照源码说明下一轮如何启动，并通过实验比较停止策略与工具异常处理。 |
| **三、运行控制** | 对照 NextStep 源码讲解继续、交接、暂停和结束的条件，以取消订单为例演示交接、审批和恢复。 |
| **四、设计取舍与后续问题** | 先用三组记录回顾本次链路，再总结 SDK 的默认行为、业务需要作出的决策，以及实验结论的适用范围，引出下一场的 LangGraph 显式工作流。 |

## 一、OpenAI Agents SDK 的核心组件与运行架构

### 1.1 Agent 与 Runner：定义助手，启动运行

引入里，程序用一个循环把模型和工具串起来。换成 OpenAI Agents SDK，**哪些内容需要开发者提前配置？谁负责执行这个循环？**

- **Agent 保存助手的配置。** 开发者用它定义助手的职责、使用的模型和可用的工具。
- **Runner 负责执行。** 应用把起始 Agent 和本次输入交给 Runner，由它调用模型、处理响应并决定下一步。

[打开 Colab 练习本](https://colab.research.google.com/github/Codefreyy/openai-agents-sdk-learn/blob/main/%E5%A4%96%E5%8D%96%E5%AE%A2%E6%9C%8D-Agent%E5%BE%AA%E7%8E%AF.ipynb)，运行前 4 个代码格。前两个安装并导入依赖，后两个对应下面的示例。

```python
support = Agent(
    name="外卖客服",
    instructions="用简短中文回答顾客的外卖订单问题。",
    model=ScriptedModel([
        [assistant_message("你好，我是外卖客服。请问需要什么帮助？")]
    ]),
)
greeting = await Runner.run(support, "你好")
print(greeting.final_output)
```

```text
你好，我是外卖客服。请问需要什么帮助？
```

代码里可以看到 **Agent 的三个配置项** [名称与工具列表](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/src/agents/agent.py#L187-L201) · [指令、交接与模型](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/src/agents/agent.py#L319-L364)

| 配置项 | 作用 | 本例中的设置 |
| --- | --- | --- |
| **name** | 标识当前助手，便于区分由谁处理请求 | 外卖客服 |
| **instructions** | 告诉模型应当怎样处理任务 | 用简短中文回答顾客的外卖订单问题 |
| **model** | 指定 Runner 每轮调用的模型 | ScriptedModel，预先设定一条问候语 |

> **ScriptedModel** 是 SDK 提供的测试模型。它按预设顺序返回响应，所以这段代码无需 API Key 就能跑出示例中的问候语。 [ScriptedModel 定义](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/src/agents/testing/model.py#L249-L259)

**Runner.run() 是异步运行入口。** 这次调用启动了一次运行，称为一次 **Run**。代码中的 **await** 表示等待 Runner 返回结果。 [Runner.run 的输入与执行循环](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/src/agents/run.py#L279-L305)

打印出来的问候语来自 **greeting.final_output**。这次运行由 Runner 接手了引入里手写的执行循环。接下来沿着顾客发来的“你好”，看看 Runner 在返回答复前做了哪些事，和SDK其他组件是怎么配合的。

<a name="agent-loop-architecture"></a>

### 1.2 Agent Loop：Runner 如何推进一次运行

**Agent Loop 是 Runner 逐轮推进任务的过程。** 每轮调用模型并处理响应，再根据本轮的 **NextStep** 决定这次运行往哪走。需要继续时，Runner 带着更新后的输入进入下一轮。

> **③ 单轮执行在 ② Runner 的循环里面。** 图中的红线标出刚才“你好”实际走过的路径。

Runner 用外卖客服的配置和顾客的“你好”发起模型调用。模型直接给出问候语，本轮沿“直接答复”走到 **NextStep**，然后结束运行。

```mermaid
flowchart TB
    A["① Agent Configuration · 助手配置<br/>外卖客服的指令与模型"] --> L
    U["用户输入：你好"] --> L

    subgraph R["② Agent Runtime · Runner 与 Agent Loop"]
        L["以当前 Agent 开始一轮"]
        subgraph T["③ Model & Tool Execution · 单轮执行"]
            M["调用 Model<br/>发送指令与“你好”"]
            P["处理模型响应<br/>收到客服问候语"]
            X["Tool · 本地函数工具<br/>例如 lookup_order（查单）"]
            M --> P
            P -->|"工具请求可执行时，Runner 按名称调用"| X
        end
        N{"本轮下一步 · NextStep"}
        L --> M
        X -->|"记录工具返回值"| N
        P -->|"直接答复"| N
        P -->|"交接或待审批"| N
        N -->|"继续：带上工具结果"| L
        N -->|"Handoff：切换当前 Agent"| L
    end

    N -->|"结束"| F["④ Run Artifacts · 运行结果与记录<br/>本次读取 final_output"]
    N -->|"暂停"| F
    G["Guardrails · 在配置的位置检查"] -.-> R
    V["Tracing · 记录运行过程"] -.-> R

    style R fill:#F5F8FC,stroke:#AFBFD1,color:#233D58
    style T fill:#FFFFFF,stroke:#CBD5DF,color:#33495F
    classDef auxiliary fill:#F6F7F8,stroke:#A8B1BA,stroke-dasharray:4 3,color:#485563
    classDef active fill:#FFF3EC,stroke:#B93823,stroke-width:1.5px,color:#68261B
    classDef inactive fill:#F7F9FC,stroke:#ABB6C2,color:#435568
    class A,U,L,M,P,N,F active
    class X inactive
    class G,V auxiliary
    linkStyle default stroke:#A3ADBA,stroke-width:1px
    linkStyle 0,1,2,4,6,10 stroke:#B93823,stroke-width:4px,color:#842D1E
```

| 图中模块 | 职责与阅读提示 |
| --- | --- |
| **① Agent Configuration · 配置** | Runner 从当前 Agent 读取指令、模型和可用能力。 |
| **② Agent Runtime · 运行时** | Runner 管理整个循环，根据本轮的 **NextStep** 决定接下来怎么走。 |
| **③ Model & Tool Execution · 单轮执行** | 这一轮会调用模型、处理响应，并在需要时执行工具。第二章用查单实验展开这条支路。 |
| **④ Run Artifacts · 运行产物** | 应用通过 **RunResult** 读取结果和运行记录，下一节就用 **greeting** 验证刚才走了几轮。 |

图中的虚线连到 **Guardrails** 和 **Tracing**，分别用于在配置的位置做检查和记录运行过程。

### 1.3 RunResult：如何从运行记录验证执行过程

图上画的是一轮。**只看屏幕上打印的一句问候语，能确定模型只调用了一次吗？**

**RunResult 是应用观察一次运行的入口。** 在 1.1 运行“你好”时，Runner 返回了 **greeting**。当时那一格已经打印了最终答复。下面的观察格继续读取同一个结果，看看有几条模型响应、产生了哪些运行项，以及有没有停下来等审批。 [RunResult 的字段定义](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/src/agents/result.py#L369-L384)[官方运行结果指南](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/docs/results.md#choose-the-right-result-surface)

| 想知道什么 | 用本例的greeting读取 |
| --- | --- |
| 顾客最终看到什么答复？ | **greeting.final_output** |
| 收到了几条模型响应？ | **len(greeting.raw_responses)** |
| 产生了哪些类型的运行项？ | **[item.type for item in greeting.new_items]** |
| 有多少操作在等审批？ | **len(greeting.interruptions)** |

在 Colab 运行打印“模型响应数”的代码格。 这次观察到 **1 条模型响应**、**1 条助手消息（message_output_item）**、**0 个待审批事项**，与图中“直接答复并结束”的路径对应。

**为什么要看两份记录？**　模型的一条响应可能包含多个工具请求，SDK 还会分别记录工具输出。因此，想数模型响应就看 **raw_responses**，想还原执行过程就看 **new_items**。

OK，饥饿的顾客问完“你好”，确认客服有回应后，紧接着问“我刚点的外卖到哪了？”。客服需要先从订单系统查到配送状态。给它加上查单工具，再用同样的方法看记录。**我们来看看SDK里具体发生了什么。**

## 二、Agent Loop 源码解析：一次查单请求的完整链路

### 2.1 Run、Turn 与 Agent Loop 的关系

在 Colab 先运行“准备订单、工具和模拟模型”，再运行下一格发起查单。准备格给 **order_agent** 配上查单工具，并让模拟模型在第一轮提出查单请求。和“你好”的例子一样，应用只调用一次 **Runner.run()**。

```python
lookup_result = await Runner.run(order_agent, "我的外卖 A17 到哪了？")
```

跑完后，和上节一样，先数 **raw_responses** 里的模型响应，再看日志里第二轮收到了什么。

```text
进入查询函数： A17
第二轮收到： lookup_1 商家已接单，骑手尚未取餐
模型调用次数： 2
顾客看到： 帮您查到了：商家已接单，骑手尚未取餐
```

> [!NOTE]
>
> **怎样计算轮数？**　一次查单调用了两次模型，中间还执行了一次函数。查单函数本身算一轮吗？
>
> | 概念 | 含义 | 在源码里看哪里 |
> | --- | --- | --- |
> | **Run · 一次运行** | 从给定的 Agent 和输入开始处理任务。遇到审批时可以暂停，随后从保存的状态继续。 | **Runner.run()** 是入口 |
> | **Turn · 一轮** | 一次逻辑上的模型调用，加上 SDK 对这次响应的处理。执行本轮请求的工具也算在这一轮里。 | **run_single_turn()** |
> | **Agent Loop · 执行循环** | Runner 每轮读取下一步，决定继续、切换 Agent、暂停或结束。一次 Run 可以只走一轮。 | **AgentRunner._run_impl()** 中的外层循环 |

**对照两次实验。** “你好”和“查 A17”各启动了 1 次 Run。前者只有 1 条模型响应，后者有 2 条。查单函数执行了 1 次，算在第一轮里。**Runner 带上配送状态再次调用模型时，第二轮才开始。** [Runner 生命周期 · Turn 的边界](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/.agents/references/runner-lifecycle.md#turn-boundary)

```text
一次 Runner.run(...)
├─ Turn 1：调用模型 → 收到查单请求 → 执行函数 → 得到配送状态
└─ Turn 2：带上配送状态调用模型 → 得到顾客答复 → 返回最终输出
```

**源码定位。** 在这条非流式路径上，从公开入口往下读，重点找出哪一层负责循环、哪一层负责单轮执行。

```text
Runner.run()
  → AgentRunner.run()
    → AgentRunner._run_impl()     管理外层循环
      → run_single_turn()         处理其中一轮
```

查单时，外层循环先后两次调用 **run_single_turn()**。读源码时可以先停在 **_run_impl()** 调用它的那一行，再进入单轮内部。 [公开入口 Runner.run](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/src/agents/run.py#L279-L352) · [外层循环调用 run_single_turn](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/src/agents/run.py#L1909)

**对照时序图。** 2.2 跟着 Turn 1 看模型如何提出请求、程序如何取得配送状态。2.3 再沿着两轮交界处的 **lookup_1**，看这条结果怎样进入 Turn 2。

```mermaid
sequenceDiagram
    autonumber
    participant C as 顾客
    participant R as Runner
    participant M as 模型（ScriptedModel）
    box rgb(231, 246, 238) Function Tool
        participant T as lookup_order
    end
    participant O as 订单表 orders

    C->>R: 我的外卖 A17 到哪了？
    Note over R: Turn 1：准备当前 Agent 的指令、输入与工具声明
    rect rgb(231, 246, 238)
        R->>M: 指令 + 用户输入 + lookup_order 的工具声明
        M-->>R: function_call lookup_order(order_id="A17")<br/>call_id = lookup_1
    end
    R->>T: lookup_order(order_id="A17")
    T->>O: orders["A17"]
    O-->>T: 商家已接单，骑手尚未取餐
    T-->>R: 返回配送状态
    Note over R: 构造 function_call_output（call_id = lookup_1）<br/>本轮结果：NextStepRunAgain
    Note over R: Turn 2：带上工具结果再次调用模型
    R->>M: 原问题 + 工具请求 + function_call_output
    M-->>R: 帮您查到了：商家已接单，骑手尚未取餐
    Note over R: NextStepFinalOutput
    R-->>C: final_output
```

### 2.2 Function Tool：工具的定义、注册与执行

模型怎么知道查单要传什么参数？它返回一个工具名，程序又怎么找到要执行的 Python 函数？

> [!NOTE]
>
> **Function Tool ？**　OpenAI Agents SDK 用 **FunctionTool** 对象包装一个 Python 函数。它同时保存1）给模型看的工具声明和供程序执行的调用入口。小写的 **function_tool** 是创建这个对象的辅助函数。 [FunctionTool 字段定义](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/src/agents/tool.py#L455-L480)

```mermaid
flowchart TB
    F["Python 函数 · lookup_order"] -->|"function_tool 生成"| T["FunctionTool 对象 · lookup_tool"]
    T --> D["工具声明<br/>name · description · params_json_schema"]
    T --> I["本地调用入口<br/>on_invoke_tool"]
    D -->|"供模型读取"| M["模型提出请求<br/>工具名和参数"]
    I -->|"校验参数后调用"| X["程序执行 lookup_order<br/>返回订单状态"]
    M -.->|"SDK 按名称匹配工具"| I
    classDef common fill:#F2F5FA,stroke:#8696AA,color:#203854
    classDef model fill:#E9F2FF,stroke:#628ABD,color:#173D68
    classDef local fill:#E7F6EF,stroke:#52947F,color:#164C3C
    class F,T common
    class D,M model
    class I,X local
    linkStyle default stroke:#657889
```

| 字段 | 职责 | 在查单例子中 |
| --- | --- | --- |
| **name** | 标识工具，供 SDK 匹配调用请求 | lookup_order |
| **description** | 向模型说明工具的用途 | 查询外卖订单当前的配送进度 |
| **params_json_schema** | 用 JSON Schema 描述参数结构 | 必须传入字符串类型的 order_id |
| **on_invoke_tool** | 供 SDK 在本地调用的入口 | 接收调用上下文和参数，调用查单函数 |

**第一步，定义并注册工具。** 先看Colab里“准备订单、工具和模拟模型”部分。

```python
orders = {"A17": "商家已接单，骑手尚未取餐"}

def lookup_order(order_id: str) -> str:
    """查询外卖订单当前的配送进度。"""
    print("进入查询函数：", order_id)
    return orders[order_id]

lookup_tool = function_tool(lookup_order)
```

**lookup_order** 负责查订单。最后一行创建工具对象 **lookup_tool**，准备格再通过 **tools=[lookup_tool]** 把它注册给 **order_agent**。到这里，客服已经具备查单能力，具体要查哪笔订单由本次请求给出。

在 Colab 运行“从工具声明到业务函数执行”下面的两格。第一格用 Python 的 getsource 显示函数源码，第二格打印工具声明。

```python
import json

print("工具名：", lookup_tool.name)
print("工具说明：", lookup_tool.description)
print(json.dumps(lookup_tool.params_json_schema, ensure_ascii=False, indent=2))
```

```text
工具名： lookup_order
工具说明： 查询外卖订单当前的配送进度。
{
  "properties": {
    "order_id": {
      "title": "Order Id",
      "type": "string"
    }
  },
  "required": [
    "order_id"
  ],
  "title": "lookup_order_args",
  "type": "object",
  "additionalProperties": false
}
```

![Python 原函数与工具声明对照](assets/lookup-order-comparison.png)

声明规定需要哪种参数，具体的订单号 **A17** 会出现在模型的调用请求里。 [tool.py · 用声明与调用入口构造函数工具](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/src/agents/tool.py#L2873-L2878)

**第二步，区分工具声明和调用请求。** Runner 把可用的工具和参数要求告诉模型，模型返回这次想调用哪个工具、传什么参数。下面对照这次模拟模型的第一轮记录。

| Runner → 模型 · 本轮请求 | 模型 → Runner · 本轮响应 |
| --- | --- |
| **指令**　先查订单，再回复配送进度。<br>**用户输入**　我的外卖 A17 到哪了？<br>**工具声明**　可用工具 **lookup_order**，需要订单号 **order_id**。 | **工具名**　**lookup_order**<br>**参数**　**{"order_id":"A17"}**<br>**调用编号**　**lookup_1** |

在 Colab 找到 `request = lookup_result.raw_responses[``0``].output[``0``]` 行。打印的三项来自 **lookup_result.raw_responses[0]** 里的工具请求。此时还没查订单。**A17** 是订单号，**lookup_1** 是这次调用的编号，后续用来把工具结果对应回这条请求。

**第三步，执行查单函数。** 上一步只看到模型提出查 A17 的请求。现在看程序有没有真的查到配送状态。

刚才运行查单时，日志里的“进入查询函数：A17”说明程序已经进入了函数。接着运行 Colab 里打印“执行记录”和“工具返回”的代码格，能从 **new_items** 读到函数的返回值“商家已接单，骑手尚未取餐”。

这次查单可以理解为执行 **lookup_order(order_id="A17")**。SDK 按请求里的工具名找到注册好的工具，把 JSON 里的订单号解析并校验后传给原函数。原函数从模拟订单表中读出配送状态。 [按工具名查找已注册工具](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/src/agents/run_internal/turn_resolution.py#L3804-L3805) · [解析参数与调用原函数](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/src/agents/tool.py#L2780-L2832) · [调用函数工具](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/src/agents/tool.py#L2287-L2289)

在 **run_single_turn()** 里，第一处调用取回模型响应，刚才看到的查单发生在第二处调用处理响应的过程中。下面的源码节选省略了其他参数和中间步骤。 [单轮输入准备、模型调用与响应处理](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/src/agents/run_internal/run_loop.py#L2831-L2923)

**run_single_turn()**

```python
new_response = await get_new_response(...) #拿到模型响应

return await get_single_step_result_from_response( #把模型的原始响应处理成这一轮的执行结果
    ...,
    new_response=new_response,
    ...
)
```

### 2.3 工具结果回传：上下文更新与下一轮调用

查单函数刚刚返回了「商家已接单，骑手尚未取餐」。接下来打开第二次模型调用的输入，看看 Runner 有没有把这条配送状态交回模型。

**模型第二轮收到了什么？**　在 Colab 运行打印“第二轮：工具结果回传与上下文更新”的代码格，观察返回值和调用编号。

```text
第二轮输入： function_call_output lookup_1 商家已接单，骑手尚未取餐
与第一轮请求编号一致： True
```

第二轮输入里有刚才查到的配送状态，调用编号还是 **lookup_1**。源码里，SDK 把函数返回值放进 **output**，把原请求的调用编号复制到 **call_id**，再把这条记录标记为 **function_call_output**。这样模型就能把这条配送状态对应到刚才的查单请求。 [构造工具结果记录](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/src/agents/items.py#L918-L922)

```python
output_item: FunctionCallOutput = {
    "call_id": tool_call.call_id,
    "output": converted_output,
    "type": "function_call_output",
}
```

**Runner 为什么会再调用一次模型？**　本例使用默认的工具结果处理策略。查单后，本轮返回 **NextStepRunAgain**，Runner 据此开始下一轮。SDK 把顾客原来的问题、模型发出的查单请求和查到的配送状态一起交给模型，由模型组织给顾客的回复。 [处理 NextStepRunAgain](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/src/agents/run.py#L2397-L2408) · [准备下一轮输入](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/src/agents/run_internal/run_loop.py#L2859-L2869)

业务也可以用 Hooks 观察每次模型调用。**on_llm_start** 能看到本轮指令和输入，**on_llm_end** 能看到模型响应。可以运行 Colab 里的「可选：用 Hooks 打印两轮模型调用」，对照第一轮返回的查单请求和第二轮输入里的工具结果。 [生命周期回调定义](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/src/agents/lifecycle.py#L18-L37)

如果查单函数返回的文字已经可以直接给顾客看，Runner 也可以在工具执行后结束。下一节用同一个查单例子对比两种策略。

### 2.4 工具停止策略：何时把工具结果直接返回给用户？

> [!NOTE]
>
> **tool_use_behavior** 是 Agent 上的配置，决定 SDK 如何使用函数工具的结果。

这里比较两种内置策略。 [Agent 的工具停止策略](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/src/agents/agent.py#L396-L409)

如果查单函数返回的文字已经可以直接展示给顾客，第二轮模型调用还有必要吗？ 回看 [1.2 运行图](#agent-loop-architecture)，两组都会执行查单工具，随后从 **NextStep** 分别走向“继续”和“结束”。我们保留相同的指令、订单、函数和第一轮工具请求，每组从同样的模拟模型脚本重新开始，只改变 **Agent** 的 **tool_use_behavior** 配置：

- **run_llm_again**：工具执行后，将结果交回模型。这是默认策略。
- **stop_on_first_tool**：在本例中，将首个函数工具的结果直接作为最终输出。

在Colab 运行练习本“停止策略对照”小节的对照单元格，两组会分别创建同一脚本的模拟模型并查询同一笔订单。直接比较两行结果中的函数执行次数、模型调用次数和最终输出即可。 [官方工具停止策略示例](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/examples/agent_patterns/forcing_tool_use.py)

| 实跑观察 | **run_llm_again** | **stop_on_first_tool** |
| --- | --- | --- |
| 查单函数执行次数 | 1 | 1 |
| 模型调用次数 | 2 | 1 |
| 模型是否收到第二轮输入 | 是，包含 **lookup_1** 和配送状态 | 没有第二轮 |
| 顾客看到的 **final_output** | 帮您查到了：商家已接单，骑手尚未取餐 | 商家已接单，骑手尚未取餐 |

**两组都完成了查单。改变的是最终答复由谁产生。** 默认策略允许模型解释工具结果，或者结合其他信息继续处理；直接结束可以省去一次模型调用，前提是应用愿意把该工具的返回值直接交给用户。假如工具返回的是内部状态码而非顾客能读懂的文字，这个取舍就会不同。

### 2.5 工具异常处理：错误交给模型，还是抛给应用？

查单函数执行失败，模型还有机会回复顾客吗？

> [!NOTE]
>
> **failure_error_function** 配在函数工具上。它决定如何把执行异常转成模型可以读取的工具结果。默认处理器返回一条通用错误消息。也可以提供自定义处理器，或设为 **None** 让异常传给应用。[工具失败处理器的调用位置](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/src/agents/tool.py#L2100-L2109)

**实验 A · 默认处理。** 换成不存在的订单号 A99，参数格式仍然正确。函数开始执行，读取订单字典时才遇到错误。

打开Colab 3.5 工具执行失败：错误交给模型，还是抛给应用？

```python
def reply_after_tool_error(call):
    tool_result = next(
        item for item in reversed(call.input)
        if item.get("type") == "function_call_output"
    )
    print("第二轮收到：", tool_result["call_id"], tool_result["output"])
    return [assistant_message("没有查到 A99 的配送信息，请核对订单号。")]

missing_agent = Agent(
    name="外卖客服",
    instructions="先查订单，再回复配送进度。",
    model=ScriptedModel([
        [function_call("lookup_order", {"order_id": "A99"}, call_id="lookup_2")],
        {"responder": reply_after_tool_error},
    ]),
    tools=[lookup_tool],
)

error_result = await Runner.run(missing_agent, "我的外卖 A99 到哪了？")
```

```text
进入查询函数： A99
第二轮收到： lookup_2 An error occurred while running the tool. Please try again.
工具输出： An error occurred while running the tool. Please try again.
模型调用次数： 2
顾客看到： 没有查到 A99 的配送信息，请核对订单号。
```

日志显示程序进入了查单函数。SDK 随后把异常转换为通用错误消息，写入 **new_items**，并通过 **NextStepRunAgain** 进入第二轮。这次工具输出只包含通用提示。顾客看到的“请核对订单号”来自本次 **ScriptedModel** 预设的回复。 [默认工具错误处理](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/src/agents/tool.py#L1997-L2002)

**实验 B · 应用接手。** 仍然查 A99，这次把工具的 **failure_error_function** 设为 **None**。观察调用方捕获了什么。

```python
strict_lookup_tool = function_tool(lookup_order, failure_error_function=None)

strict_agent = Agent(
    name="外卖客服",
    instructions="先查订单，再回复配送进度。",
    model=ScriptedModel([
        [function_call("lookup_order", {"order_id": "A99"}, call_id="lookup_3")],
    ]),
    tools=[strict_lookup_tool],
)

try:
    await Runner.run(strict_agent, "我的外卖 A99 到哪了？")
except Exception as error:
    print("Runner.run 抛出：", type(error).__name__, error)
```

```text
进入查询函数： A99
Runner.run 抛出： UserError Error running tool lookup_order: 'A99'
```

这一次 **Runner.run** 没有正常返回，循环在工具执行处终止。异常被 SDK 包装为 **UserError**，消息保留了工具名和原始错误。应用可以捕获它、重试、换成更友好的回复，或者上报。**同一个业务失败，默认策略把它留在运行循环里，关闭默认处理则把异常交回应用。**

本例的异常发生在函数执行中。练习本的课后扩展把参数改成错误类型，可以对照函数入口日志，判断错误发生在参数校验阶段还是函数体内。下一章看另一种情况，参数有效，程序还要等顾客确认才可以执行。

## 三、运行控制：继续、交接、暂停与结束

这一章沿同一笔取消订单展开。图中的查询、交接和审批，最终都会落到 Runner 对下一步的判断：继续、交接、暂停还是结束。

**外卖客服 · 从查单到取消**

```mermaid
flowchart TB
    subgraph QUERY["① 查询配送进度"]
        direction TB
        Q["顾客：我刚点的外卖到哪了？"] --> T["客服 Agent 请求查询"]
        T -->|"并行"| O["查订单状态"]
        T -->|"并行"| L["查骑手位置和预计送达时间"]
        O --> J["汇总两路结果"]
        L --> J
        J --> R{"有足够的信息吗？"}
        R -->|"信息齐全"| A["把查询结果交回模型，回复配送进度"]
        R -->|"部分查询失败或超时，可重试"| B["只重查失败项，限制重试次数"]
        B --> J
        R -->|"仍缺信息或重复请求达到上限"| C["说明已确认的进度和查不到的信息"]
    end

    subgraph HANDOFF["② 接着取消同一笔订单"]
        direction TB
        F["顾客：那帮我取消吧"] --> S["从对话历史找到刚才的订单"]
        S --> H["客服 Agent 将订单和上下文交给售后 Agent"]
        H --> V{"售后查订单状态与取消规则<br/>这笔订单可以取消吗？"}
        V -->|"不可取消"| X["说明原因，结束本次取消请求"]
        V -->|"可以取消"| P["保存订单与待执行的取消请求<br/>暂停并等待审批"]
    end

    subgraph APPROVAL["③ 审批后如何处理"]
        direction TB
        D{"收到什么审批结果？"}
        D -->|"尚未决定"| W["保持暂停"]
        D -->|"拒绝"| N["恢复运行，告知顾客订单保留"]
        D -->|"同意"| E["恢复运行，调用取消工具"]
        E --> K{"取消结果是否明确？"}
        K -->|"明确"| Y["向顾客反馈取消结果"]
        K -->|"超时，结果未知"| U["先查订单当前状态，再给出答复"]
    end

    A --> F
    C --> F
    P --> D

    classDef customer fill:#F4F6FA,stroke:#B2C0CF,color:#293E54
    classDef work fill:#EAF3FF,stroke:#7398C5,color:#1F426A
    classDef decision fill:#FFFFFF,stroke:#7398C5,color:#1F426A
    classDef approval fill:#FFF4E4,stroke:#C38A4F,color:#613E1D
    classDef fallback fill:#F6F7FA,stroke:#8996A8,stroke-dasharray:4 3,color:#43566B
    classDef outcome fill:#EDF6F1,stroke:#82A797,color:#244C3E

    class Q,F customer
    class T,O,L,J,S,H,E work
    class R,V,K decision
    class P,D,W approval
    class B,C,U fallback
    class A,X,N,Y outcome

    style QUERY fill:#F7FAFF,stroke:#B8CBE3,color:#274766
    style HANDOFF fill:#F7FAFF,stroke:#B8CBE3,color:#274766
    style APPROVAL fill:#FFFCF6,stroke:#D9BD96,color:#613E1D
    linkStyle default stroke:#65788C,stroke-width:1.4px
```

### 3.1 NextStep 与外层循环的分支处理

查单实验走过“继续”和“结束”。现在顾客说“那帮我取消吧”。取消由售后处理，还需要顾客确认。Runner 根据什么切换客服，又在哪里停下来？

**NextStep 是什么？**　SDK 处理完一轮响应后，把下一步写入 **SingleStepResult.next_step**。外层循环读取这个字段，决定接下来的动作。上一节实验 B 中异常直接抛给了应用，下面的四种信号适用于单轮正常返回的情况。 [四种信号与 SingleStepResult 的定义](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/src/agents/run_internal/run_steps.py#L163-L208)

| 内部信号 | 外层 Runner 的动作 | 本次分享中的例子 |
| --- | --- | --- |
| **NextStepRunAgain** | 保留当前 Agent，进入下一轮 | 查单后由当前客服组织答复 |
| **NextStepHandoff** | 切换当前 Agent，继续运行 | 从前台转给外卖售后 |
| **NextStepInterruption** | 返回含待审批事项的 RunResult，应用可据此取得 RunState | 售后准备取消订单，等待顾客确认 |
| **NextStepFinalOutput** | 完成收尾并返回最终结果 | 交付模型答复，或按停止策略交付工具结果 |

模型响应是判断依据之一，工具配置和当前状态也会影响走向。同样是模型请求调用函数，查单可以立即执行，取消订单却可能先返回待审批事项。 [Runner 生命周期 · 四类 NextStep](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/.agents/references/runner-lifecycle.md#step-state-machine)

一次取消任务可以跨两次 **Runner.run()** 调用。应用先发起任务并收到待审批结果，再用记录了审批决定的 **RunState** 恢复同一次 Run。恢复动作本身不会额外消耗一个 Turn。

```mermaid
flowchart TB
    A["顾客：那请帮我取消 A17"] --> B["应用启动取消任务<br/>当前 Agent：前台客服"]
    B -->|"模型请求 transfer_to_after_sales<br/>NextStepHandoff：切换当前 Agent"| C["外卖售后接管<br/>可用工具：cancel_order"]
    C -->|"模型请求 cancel_order(A17)<br/>该工具 needs_approval=True"| D["NextStepInterruption<br/>Runner 返回含 interruptions 的 RunResult"]
    D --> S["应用调用 pending.to_state() 取得 RunState<br/>用 approve 或 reject 记录顾客决定"]
    S --> Q["应用调用 Runner.run(front_desk, state)<br/>从售后的待审批处恢复同一次 Run"]
    Q -->|"同意"| E["执行 cancel_order<br/>订单状态变为已取消"]
    Q -->|"拒绝"| F["跳过 cancel_order<br/>订单保持原状态"]
    E -->|"NextStepRunAgain"| G["售后再次调用模型<br/>生成最终回复"]
    F -->|"NextStepRunAgain"| G
    G -->|"NextStepFinalOutput"| H["Runner 返回 RunResult<br/>应用读取 final_output"]

    style D fill:#D6EFEA,stroke:#28766D,stroke-width:2px,color:#154B46
    style E fill:#F3F8FA,stroke:#8DA7B2,color:#244451
    style F fill:#F6F7F8,stroke:#A8B1BA,color:#485563
```

### 3.2 Handoff：当前 Agent 的切换

**Handoff 把同一次 Run 的处理权交给目标 Agent。** 模型提出交接请求后，SDK 把当前 Agent 切换为目标 Agent。下一轮调用模型时，Runner 使用接手方的指令和工具。 [Runner 切换当前 Agent](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/src/agents/run.py#L2386-L2397)

**回到 A17。** 查单已经结束。应用把查单历史和新的取消请求交给前台，启动一次新的 Run。前台的 **handoffs** 里登记了售后，只有售后配置了 **cancel_order**。

```python
history = lookup_result.to_input_list() + [
    {"role": "user", "content": "那请帮我取消 A17。"},
]
pending = await Runner.run(front_desk, history)
```

从返回的 **pending.new_items** 中，可以读到四条记录：

```text
handoff_call_item → handoff_output_item → tool_call_item → tool_approval_item
```

**前两项记录交接。** 前台模型提出请求，SDK 完成交接。第三项记录售后模型提出的取消请求，第四项记录这次调用需要审批。

看到 **handoff_output_item**，可以确认售后已接手。要判断 A17 是否真的取消，还要看审批之后的函数执行记录和订单状态。

### 3.3 工具审批：执行前暂停、决策与恢复

**工具审批把“提出调用”和“获准执行”分成两步。** 对需要审批的函数工具，SDK 在执行前暂停，把待审批事项交给应用。应用负责取得决定并恢复运行。下面用 **needs_approval=True** 给取消函数开启审批。

```python
@function_tool(needs_approval=True)
def cancel_order(order_id: str) -> str:
    """取消指定订单，需要顾客确认。"""
    print("进入取消函数：", order_id)
    orders[order_id] = "已取消"
    return orders[order_id]
```

**needs_approval=True** 要求在函数实际执行前取得审批。售后已经请求取消，但顾客尚未确认，此时运行结果为：

```text
等待确认： 外卖售后 cancel_order {"order_id":"A17"}
审批前： 商家已接单，骑手尚未取餐
```

**Runner.run(...) 已经返回给应用，顾客的取消任务仍停在审批处。** 真正的产品可以根据 **pending.interruptions** 展示确认按钮。练习用布尔值 **approve** 表示顾客做出的决定：

```python
approval = pending.interruptions[0]
state = pending.to_state()

if approve:
    state.approve(approval)
else:
    state.reject(approval)

finished = await Runner.run(front_desk, state)
```

**两次调用 Runner.run()，怎样区分发起与恢复？**　看第二个参数。由 **pending.to_state()** 创建的运行状态保留了已经接手的售后和待审批的工具请求。恢复时，Runner 先处理这次待审批调用，再决定是否发起下一轮模型调用。 [RunResult 如何生成 RunState](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/src/agents/result.py#L606-L653) · [Runner 生命周期 · 中断恢复的边界](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/.agents/references/runner-lifecycle.md#turn-boundary)

| 传给 Runner 的输入 | 包含什么 | 接下来发生什么 |
| --- | --- | --- |
| **history · 输入列表** | 查单历史和新的取消请求 | 启动新的取消任务，从前台客服开始 |
| **state · RunState** | 暂停时的执行状态和本次审批决定 | 继续同一次取消任务，由售后处理待审批调用 |

**对照同意和拒绝。** 两组都从“商家已接单，骑手尚未取餐”开始。先看是否打印“进入取消函数”，再核对订单状态。

| 实跑观察 | 顾客同意取消 | 顾客拒绝取消 |
| --- | --- | --- |
| 取消函数有没有执行 | 执行，打印“进入取消函数：A17” | 未执行 |
| 订单最终状态 | 已取消 | 商家已接单，骑手尚未取餐 |
| 顾客看到的回复 | A17 已取消。 | 好的，保留您的订单。 |

查单时容易被看成一个动作的过程，在这里被清楚地分成了三个时点：**模型提出调用 → 程序判断是否允许执行 → 业务函数产生实际效果。** 要核实取消有没有发生，可以先看函数执行记录，再看订单表的最终状态。 [工具执行生命周期 · 执行前规划与审批](https://github.com/openai/openai-agents-python/blob/17d994bd3045dae71acda676a4ef4762ed8ecd94/.agents/references/tool-execution-lifecycle.md#plan-before-side-effects)

## 四、设计取舍、验证边界与后续问题

### 4.1 本场回顾：用三组记录检验理解

第一章讲了 Agent、模型、工具和 Runner 的分工。下面三组记录用来回顾查单链路，以及运行在什么情况下继续、交接、暂停或结束；工具失败的两条路径已经在 2.5 对照过。

| 看到的记录 | 可以得出的判断 |
| --- | --- |
| 第一轮模型返回 **lookup_order(A17)** | 模型提出了查单请求。要确认程序已经查询并取得状态，还需查看函数日志和工具输出。 |
| 第二轮模型输入出现 **function_call_output**、**lookup_1** 和配送状态 | SDK 已把函数结果与原工具请求对应，并带入下一轮。这解释了一次 Run 怎样通过两轮模型调用完成任务。 |
| 取消任务依次出现 **handoff_output_item**、**pending.interruptions** 和恢复后的 **finished.final_output**。 | 售后已接手。Runner 在工具执行前暂停，应用收集顾客决定后恢复任务。运行结束后，应用可以读取最终答复，再核对订单状态。 |

### 4.2 设计取舍：默认行为与业务控制的边界

两种设计取向，加上执行前的业务控制，在这份订单上都能观察到效果：

| 设计选择 | 开发者获得什么 | 业务方仍需负责什么 |
| --- | --- | --- |
| **用少量构件组织任务** | 前台和售后各自配置能力，共用同一个 Runner。接入查单只需实现并注册函数 | 决定数据从哪里来、谁能使用工具。排查具体运行时，还要区分工具声明、模型请求和实际执行 |
| **提供可定制的默认循环** | 默认将查单结果交回模型。改变停止策略后，同一个业务函数可以直接产生最终输出 | 判断工具原始结果是否适合用户，是否值得再调用模型整合或解释 |
| **在函数执行前保留业务控制** | 对修改订单这类有副作用的操作，可以识别请求、暂停审批，再按决定恢复 | 应用要展示待审批事项、收集顾客决定，并正确处理返回状态 |

本场的查单、停止策略对照，以及审批同意与拒绝，均使用练习代码在 Cloud IDE 的 **openai-agents==0.24.0** 环境实际运行。实验验证的是**给定模型响应以后，SDK 怎样组织执行**。真实模型能否稳定选择正确工具、线上订单系统怎样鉴权，以及进程重启后怎样恢复，属于不同的验证问题。

### 4.3 从运行循环到显式工作流

今天，我们沿着一条已经发生的运行轨迹，解释了每一步为什么这样走。最后给同一份订单增加一条业务要求：

> 取消前必须先核验订单。未接单可以直接取消，已接单需要商家确认，已取餐要转给人工客服。开发者怎样把这三条路径提前写清楚，又怎样知道当前订单走到了哪里？

这个问题承接下一场 **LangGraph：如何用状态、节点和连线组织并执行一个任务**。两场放在一起，值得比较的是一个具体的工程决策：**哪些下一步适合由程序结合模型输出在运行时决定，哪些业务规则值得提前写进流程？**
