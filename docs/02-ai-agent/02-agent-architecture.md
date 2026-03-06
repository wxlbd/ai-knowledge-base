# 02-Agent 架构

> 15 分钟理解 AI Agent 的设计模式和实现方式

## 🏗️ Agent 架构概览

```
┌──────────────────────────────────────────────────────────┐
│                     用户界面                              │
│              (Web/API/聊天界面/语音)                      │
└────────────────────┬─────────────────────────────────────┘
                     │ 用户指令
                     ↓
┌──────────────────────────────────────────────────────────┐
│                   Agent 核心                              │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐         │
│  │  感知模块   │  │  决策引擎   │  │  执行模块   │         │
│  │ Perception │→ │  Planning  │→ │  Action    │         │
│  └────────────┘  └────────────┘  └────────────┘         │
│         ↑               ↑               ↓                │
│         └───────────────┴──────────────┘                │
│                    反馈循环                              │
└──────────────────────────────────────────────────────────┘
         ↓                ↓                ↓
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│   记忆系统   │  │   工具集     │  │   监控系统   │
│   Memory    │  │   Tools     │  │   Monitor   │
└─────────────┘  └─────────────┘  └─────────────┘
```

## 🧠 核心模块详解

### 1. 感知模块 (Perception)

**职责：** 接收和理解输入

```go
type Perception struct {
    // 接收用户输入
    userInput string
    
    // 接收传感器数据
    sensorData map[string]interface{}
    
    // 接收系统事件
    events []Event
}

func (p *Perception) Process() Input {
    // 1. 收集所有输入
    // 2. 过滤噪声
    // 3. 格式化后传给决策引擎
    return formattedInput
}
```

**输入类型：**
- 用户文本/语音
- 设备传感器数据
- 系统告警事件
- 定时任务触发

### 2. 决策引擎 (Planning)

**职责：** 思考、规划、决策

```go
type Planning struct {
    llm         LLMClient      // 大模型
    memory      Memory         // 记忆
    tools       []Tool         // 可用工具
}

func (p *Planning) Decide(input Input) Plan {
    // 1. 理解意图
    intent := p.llm.Understand(input)
    
    // 2. 检索相关记忆
    context := p.memory.Search(intent)
    
    // 3. 规划步骤
    steps := p.llm.Plan(intent, context, p.tools)
    
    // 4. 返回执行计划
    return Plan{Steps: steps}
}
```

**决策流程：**
```
输入 → 理解意图 → 检索记忆 → 选择工具 → 规划步骤 → 输出计划
```

### 3. 执行模块 (Action)

**职责：** 执行计划、调用工具

```go
type Action struct {
    tools map[string]Tool
}

func (a *Action) Execute(plan Plan) Result {
    results := []Result{}
    
    for _, step := range plan.Steps {
        // 1. 选择工具
        tool := a.tools[step.ToolName]
        
        // 2. 执行
        result := tool.Run(step.Params)
        
        // 3. 记录结果
        results = append(results, result)
        
        // 4. 检查是否需要调整计划
        if result.NeedReplan {
            return Result{NeedReplan: true, Data: results}
        }
    }
    
    return Result{Success: true, Data: results}
}
```

### 4. 记忆系统 (Memory)

**职责：** 存储和检索信息

```go
type Memory struct {
    shortTerm []Conversation  // 短期记忆（对话历史）
    longTerm  KnowledgeBase   // 长期记忆（知识库）
}

// 短期记忆：最近对话
func (m *Memory) AddConversation(msg Message) {
    m.shortTerm = append(m.shortTerm, msg)
    // 保持最近 N 条
    if len(m.shortTerm) > MaxHistory {
        m.shortTerm = m.shortTerm[1:]
    }
}

// 长期记忆：知识库检索
func (m *Memory) Search(query string) Context {
    // 向量检索、关键词匹配等
    return relevantContext
}
```

**记忆类型：**
| 类型 | 内容 | 用途 |
|------|------|------|
| **短期记忆** | 最近对话历史 | 保持对话连贯性 |
| **长期记忆** | 知识库、文档 | 提供专业知识 |
| **工作记忆** | 当前任务状态 | 跟踪执行进度 |

### 5. 工具集 (Tools)

**职责：** 提供可执行的能力

```go
type Tool interface {
    Name() string
    Description() string
    Run(params map[string]interface{}) (interface{}, error)
}

// 示例：查询设备状态工具
type GetDeviceStatusTool struct {
    deviceAPI DeviceAPI
}

func (t *GetDeviceStatusTool) Run(params map[string]interface{}) (interface{}, error) {
    deviceID := params["device_id"].(string)
    return t.deviceAPI.GetStatus(deviceID)
}

func (t *GetDeviceStatusTool) Name() string {
    return "get_device_status"
}

func (t *GetDeviceStatusTool) Description() string {
    return "查询指定设备的运行状态"
}
```

**常见工具类型：**
- API 调用工具
- 数据库查询工具
- 文件操作工具
- 设备控制工具
- 通知发送工具

## 🎯 常见架构模式

### 模式 1：ReAct (Reason + Act)

**最经典的 Agent 模式**

```
思考 (Thought) → 行动 (Action) → 观察 (Observation) → 循环
```

**工作流程：**
```
用户：查询 3 号楼空调状态

Agent:
Thought: 需要查询设备状态
Action: get_device_status(device_id="3F-AC-001")
Observation: {"temp": 26, "status": "running", "power": 1200}
Thought: 数据已获取，可以回复
Action: respond("3 号楼空调运行正常，温度 26℃...")
```

**Go 实现示例：**
```go
func (a *Agent) ReActLoop(task string) string {
    history := []string{}
    
    for i := 0; i < MaxIterations; i++ {
        // 1. 思考下一步
        thought := a.llm.Think(task, history)
        
        // 2. 决定行动
        action := a.llm.ChooseAction(thought, a.tools)
        
        // 3. 执行行动
        if action.Type == "final_answer" {
            return action.Result
        }
        
        observation := a.tools[action.Name].Run(action.Params)
        
        // 4. 记录到历史
        history = append(history, thought, action.String(), observation)
    }
    
    return "达到最大迭代次数，未能完成任务"
}
```

### 模式 2：Plan-and-Execute

**先规划，后执行**

```
制定完整计划 → 逐步执行 → 汇总结果
```

**适用场景：** 复杂多步骤任务

```go
func (a *Agent) PlanAndExecute(task string) string {
    // 1. 制定完整计划
    plan := a.llm.Plan(task, a.tools)
    // plan.Steps = [
    //   {tool: "query_device", params: {...}},
    //   {tool: "analyze_data", params: {...}},
    //   {tool: "generate_report", params: {...}},
    // ]
    
    // 2. 执行每一步
    results := []interface{}{}
    for _, step := range plan.Steps {
        result := a.tools[step.Tool].Run(step.Params)
        results = append(results, result)
    }
    
    // 3. 汇总结果
    return a.llm.Summarize(task, results)
}
```

### 模式 3：反射模式 (Reflection)

**执行后自我检查**

```
执行 → 检查结果 → 反思改进 → 重新执行（如需要）
```

```go
func (a *Agent) ReflectAndExecute(task string) string {
    // 1. 初次执行
    result := a.Execute(task)
    
    // 2. 自我检查
    critique := a.llm.Critique(result)
    
    // 3. 如有问题，改进后重做
    if critique.HasIssues {
        improvedPlan := a.llm.ImprovePlan(task, critique)
        result = a.Execute(improvedPlan)
    }
    
    return result
}
```

### 模式 4：多 Agent 协作

**多个 Agent 分工合作**

```
┌─────────────┐
│ 协调 Agent   │ ← 任务分发
└──────┬──────┘
       │
   ┌───┴───┬───────────┐
   ↓       ↓           ↓
┌─────┐ ┌─────┐   ┌─────────┐
│查询  │ │分析 │   │报告生成 │
│Agent │ │Agent │   │ Agent   │
└─────┘ └─────┘   └─────────┘
```

```go
type MultiAgentSystem struct {
    coordinator *Agent
    workers     map[string]*Agent
}

func (m *MultiAgentSystem) HandleTask(task string) string {
    // 协调者分解任务
    subtasks := m.coordinator.Decompose(task)
    
    // 分发给工作者
    results := make(chan string, len(subtasks))
    for _, subtask := range subtasks {
        worker := m.selectWorker(subtask)
        go func() {
            results <- worker.Execute(subtask)
        }()
    }
    
    // 汇总结果
    return m.coordinator.Summarize(collect(results))
}
```

## 🔧 IoT 场景架构设计

### 场景：设备告警处理 Agent

```go
type AlertHandlerAgent struct {
    perception  *Perception
    planning    *Planning
    action      *Action
    memory      *Memory
    
    // 专用工具
    tools: {
        "query_device":     &QueryDeviceTool{},
        "query_history":    &QueryHistoryTool{},
        "send_notification": &SendNotificationTool{},
        "execute_command":  &ExecuteCommandTool{},
        "create_ticket":    &CreateTicketTool{},
    }
}

func (a *AlertHandlerAgent) Handle(alert Alert) {
    // 1. 感知告警
    input := a.perception.ReceiveAlert(alert)
    
    // 2. 决策处理方案
    plan := a.planning.Decide(input)
    
    // 3. 执行
    result := a.action.Execute(plan)
    
    // 4. 记录到记忆
    a.memory.Store(alert, result)
}
```

**处理流程：**
```
告警触发
   ↓
查询设备实时状态
   ↓
查询历史数据（判断是否偶发）
   ↓
分析告警级别
   ↓
根据级别执行：
  ├─ 轻微：记录日志
  ├─ 一般：发送通知
  ├─ 严重：通知 + 建议措施
  └─ 紧急：通知 + 自动处置 + 等待确认
   ↓
创建工单（如需要）
   ↓
持续监控直到恢复
```

## ⚠️ 设计注意事项

### 1. 超时控制
```go
// 防止无限循环
const MaxIterations = 10
const Timeout = 30 * time.Second

func (a *Agent) ExecuteWithTimeout(task string) (string, error) {
    ctx, cancel := context.WithTimeout(context.Background(), Timeout)
    defer cancel()
    
    done := make(chan string)
    go func() {
        done <- a.Execute(task)
    }()
    
    select {
    case result := <-done:
        return result, nil
    case <-ctx.Done():
        return "", fmt.Errorf("执行超时")
    }
}
```

### 2. 错误处理
```go
func (a *Agent) ExecuteWithRetry(task string) (string, error) {
    var lastErr error
    
    for attempt := 1; attempt <= MaxRetries; attempt++ {
        result, err := a.Execute(task)
        if err == nil {
            return result, nil
        }
        
        lastErr = err
        
        // 指数退避
        time.Sleep(time.Duration(attempt*attempt) * time.Second)
    }
    
    return "", fmt.Errorf("多次尝试后失败：%w", lastErr)
}
```

### 3. 权限控制
```go
type ToolPermission struct {
    ToolName   string
    RequireAuth bool
    MaxRiskLevel int
}

func (a *Agent) CheckPermission(tool Tool, params interface{}) error {
    perm := a.permissions[tool.Name()]
    
    if perm.RequireAuth && !a.isAuthenticated {
        return fmt.Errorf("需要认证")
    }
    
    riskLevel := a.assessRisk(tool, params)
    if riskLevel > perm.MaxRiskLevel {
        return fmt.Errorf("需要人工审批")
    }
    
    return nil
}
```

## 📝 核心要点

1. **ReAct 是基础** - 先掌握思考 - 行动 - 观察循环
2. **工具设计是关键** - 好的工具让 Agent 更强大
3. **记忆决定智能** - 短期 + 长期记忆配合
4. **安全第一位** - 超时、重试、权限控制不可少

## 🎓 下一步

- [Go AI 生态](../03-go-agent-dev/01-go-ai-ecosystem.md) - Go 语言工具和框架
- [构建 Agent](../03-go-agent-dev/02-building-agent.md) - 从零开始实现

## 📚 参考资料

- [ReAct Paper](https://arxiv.org/abs/2210.03629)
- [LangChain Architecture](https://python.langchain.com/docs/concepts/)
- [AutoGen Multi-Agent](https://microsoft.github.io/autogen/)

---

**阅读时间:** 15 分钟  
**难度:** ⭐⭐⭐☆☆
