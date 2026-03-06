# 02-构建 Agent

> 30 分钟从零开始实现一个 IoT 设备管理 Agent

## 🎯 目标

实现一个能完成以下任务的 Agent：
1. 回答用户关于设备的问题
2. 查询设备状态
3. 发送告警通知
4. 生成设备报告

## 📦 项目初始化

### 1. 创建项目

```bash
mkdir iot-agent
cd iot-agent
go mod init iot-agent
```

### 2. 安装依赖

```bash
go get github.com/sashabaranov/go-openai
go get github.com/gin-gonic/gin
go get github.com/invopop/jsonschema
go get gorm.io/gorm
go get gorm.io/driver/sqlite
```

### 3. 项目结构

```
iot-agent/
├── main.go              # 入口
├── agent/
│   ├── agent.go         # Agent 核心
│   └── tools.go         # 工具定义
├── llm/
│   └── client.go        # LLM 客户端
├── tools/
│   ├── device.go        # 设备查询工具
│   └── notification.go  # 通知工具
└── config/
    └── config.go        # 配置
```

## 🔧 第一步：LLM 客户端封装

```go
// llm/client.go
package llm

import (
    "context"
    openai "github.com/sashabaranov/go-openai"
)

type Client struct {
    client *openai.Client
    model  string
}

type Config struct {
    APIKey  string
    BaseURL string // 国内 API 需要设置
    Model   string
}

func NewClient(cfg Config) *Client {
    config := openai.DefaultConfig(cfg.APIKey)
    if cfg.BaseURL != "" {
        config.BaseURL = cfg.BaseURL
    }
    
    return &Client{
        client: openai.NewClientWithConfig(config),
        model:  cfg.Model,
    }
}

type Message struct {
    Role    string
    Content string
}

func (c *Client) Chat(messages []Message) (string, error) {
    openaiMessages := make([]openai.ChatCompletionMessage, len(messages))
    for i, m := range messages {
        openaiMessages[i] = openai.ChatCompletionMessage{
            Role:    m.Role,
            Content: m.Content,
        }
    }
    
    resp, err := c.client.CreateChatCompletion(
        context.Background(),
        openai.ChatCompletionRequest{
            Model:    c.model,
            Messages: openaiMessages,
        },
    )
    if err != nil {
        return "", err
    }
    
    return resp.Choices[0].Message.Content, nil
}

func (c *Client) ChatWithFunctions(messages []Message, functions []openai.FunctionDefinition) (string, []openai.FunctionCall, error) {
    openaiMessages := make([]openai.ChatCompletionMessage, len(messages))
    for i, m := range messages {
        openaiMessages[i] = openai.ChatCompletionMessage{
            Role:    m.Role,
            Content: m.Content,
        }
    }
    
    resp, err := c.client.CreateChatCompletion(
        context.Background(),
        openai.ChatCompletionRequest{
            Model:     c.model,
            Messages:  openaiMessages,
            Functions: functions,
        },
    )
    if err != nil {
        return "", nil, err
    }
    
    choice := resp.Choices[0]
    return choice.Message.Content, choice.Message.FunctionCalls, nil
}
```

## 🛠️ 第二步：定义工具接口

```go
// tools/tool.go
package tools

type Tool interface {
    Name() string
    Description() string
    Parameters() map[string]interface{}
    Execute(params map[string]interface{}) (interface{}, error)
}
```

### 设备查询工具

```go
// tools/device.go
package tools

import (
    "fmt"
    "time"
)

type DeviceTool struct {
    // 实际项目中这里是数据库连接或 API 客户端
    devices map[string]*Device
}

type Device struct {
    ID        string
    Name      string
    Status    string  // online, offline, warning
    Temperature float64
    LastSeen  time.Time
}

func NewDeviceTool() *DeviceTool {
    // 模拟设备数据
    return &DeviceTool{
        devices: map[string]*Device{
            "DEV-001": {ID: "DEV-001", Name: "1 号楼空调", Status: "online", Temperature: 26.5, LastSeen: time.Now()},
            "DEV-002": {ID: "DEV-002", Name: "2 号楼空调", Status: "online", Temperature: 27.0, LastSeen: time.Now()},
            "DEV-003": {ID: "DEV-003", Name: "3 号楼空调", Status: "warning", Temperature: 42.0, LastSeen: time.Now()},
        },
    }
}

func (t *DeviceTool) Name() string {
    return "get_device_status"
}

func (t *DeviceTool) Description() string {
    return "查询指定设备的运行状态，包括温度、在线状态等"
}

func (t *DeviceTool) Parameters() map[string]interface{} {
    return map[string]interface{}{
        "type": "object",
        "properties": map[string]interface{}{
            "device_id": map[string]interface{}{
                "type": "string",
                "description": "设备 ID，例如 DEV-001",
            },
        },
        "required": []string{"device_id"},
    }
}

func (t *DeviceTool) Execute(params map[string]interface{}) (interface{}, error) {
    deviceID, ok := params["device_id"].(string)
    if !ok {
        return nil, fmt.Errorf("device_id 必须是字符串")
    }
    
    device, exists := t.devices[deviceID]
    if !exists {
        return nil, fmt.Errorf("设备不存在：%s", deviceID)
    }
    
    return map[string]interface{}{
        "device_id":   device.ID,
        "name":        device.Name,
        "status":      device.Status,
        "temperature": device.Temperature,
        "last_seen":   device.LastSeen.Format(time.RFC3339),
    }, nil
}

// 查询所有设备列表
type ListDevicesTool struct {
    devices map[string]*Device
}

func (t *ListDevicesTool) Name() string {
    return "list_devices"
}

func (t *ListDevicesTool) Description() string {
    return "列出所有设备的基本信息"
}

func (t *ListDevicesTool) Parameters() map[string]interface{} {
    return map[string]interface{}{
        "type": "object",
        "properties": map[string]interface{}{
            "status": map[string]interface{}{
                "type": "string",
                "description": "可选，按状态筛选（online/offline/warning）",
            },
        },
    }
}

func (t *ListDevicesTool) Execute(params map[string]interface{}) (interface{}, error) {
    var result []map[string]interface{}
    
    for _, device := range t.devices {
        // 如果有状态筛选
        if status, ok := params["status"].(string); ok {
            if device.Status != status {
                continue
            }
        }
        
        result = append(result, map[string]interface{}{
            "device_id": device.ID,
            "name":      device.Name,
            "status":    device.Status,
        })
    }
    
    return result, nil
}
```

### 通知工具

```go
// tools/notification.go
package tools

import (
    "fmt"
    "log"
    "time"
)

type NotificationTool struct {
    // 实际项目中这里是邮件/短信/钉钉等通知服务
}

func NewNotificationTool() *NotificationTool {
    return &NotificationTool{}
}

func (t *NotificationTool) Name() string {
    return "send_notification"
}

func (t *NotificationTool) Description() string {
    return "发送告警或通知给运维人员"
}

func (t *NotificationTool) Parameters() map[string]interface{} {
    return map[string]interface{}{
        "type": "object",
        "properties": map[string]interface{}{
            "recipient": map[string]interface{}{
                "type": "string",
                "description": "接收人，例如 '运维组' 或具体人名",
            },
            "message": map[string]interface{}{
                "type": "string",
                "description": "通知内容",
            },
            "priority": map[string]interface{}{
                "type": "string",
                "description": "优先级：low/medium/high/urgent",
            },
        },
        "required": []string{"recipient", "message"},
    }
}

func (t *NotificationTool) Execute(params map[string]interface{}) (interface{}, error) {
    recipient, _ := params["recipient"].(string)
    message, _ := params["message"].(string)
    priority, _ := params["priority"].(string)
    
    if priority == "" {
        priority = "medium"
    }
    
    // 实际项目中这里会调用通知 API
    log.Printf("[通知] 发送给 %s [%s]: %s", recipient, priority, message)
    
    return map[string]interface{}{
        "success":   true,
        "timestamp": time.Now().Format(time.RFC3339),
        "message":   fmt.Sprintf("已发送通知给 %s", recipient),
    }, nil
}
```

## 🧠 第三步：实现 Agent 核心

```go
// agent/agent.go
package agent

import (
    "fmt"
    "encoding/json"
    
    "iot-agent/llm"
    "iot-agent/tools"
    openai "github.com/sashabaranov/go-openai"
)

type Agent struct {
    llmClient *llm.Client
    tools     map[string]tools.Tool
    history   []llm.Message
}

func NewAgent(llmClient *llm.Client, toolList []tools.Tool) *Agent {
    toolsMap := make(map[string]tools.Tool)
    for _, tool := range toolList {
        toolsMap[tool.Name()] = tool
    }
    
    return &Agent{
        llmClient: llmClient,
        tools:     toolsMap,
        history:   []llm.Message{},
    }
}

// 将工具转换为 LLM 函数定义
func (a *Agent) getFunctionDefinitions() []openai.FunctionDefinition {
    var functions []openai.FunctionDefinition
    
    for _, tool := range a.tools {
        paramsJSON, _ := json.Marshal(tool.Parameters())
        
        functions = append(functions, openai.FunctionDefinition{
            Name:        tool.Name(),
            Description: tool.Description(),
            Parameters:  string(paramsJSON),
        })
    }
    
    return functions
}

// 处理用户消息
func (a *Agent) Chat(userMessage string) (string, error) {
    // 1. 添加用户消息到历史
    a.history = append(a.history, llm.Message{
        Role:    "user",
        Content: userMessage,
    })
    
    // 2. 获取函数定义
    functions := a.getFunctionDefinitions()
    
    // 3. 调用 LLM
    response, functionCalls, err := a.llmClient.ChatWithFunctions(a.history, functions)
    if err != nil {
        return "", err
    }
    
    // 4. 如果有函数调用，执行
    if len(functionCalls) > 0 {
        return a.handleFunctionCalls(functionCalls)
    }
    
    // 5. 添加 AI 回复到历史
    a.history = append(a.history, llm.Message{
        Role:    "assistant",
        Content: response,
    })
    
    return response, nil
}

// 处理函数调用
func (a *Agent) handleFunctionCalls(functionCalls []openai.FunctionCall) (string, error) {
    var results []string
    
    for _, call := range functionCalls {
        // 解析参数
        var params map[string]interface{}
        if err := json.Unmarshal([]byte(call.Function.Arguments), &params); err != nil {
            return "", fmt.Errorf("解析参数失败：%w", err)
        }
        
        // 找到对应工具
        tool, exists := a.tools[call.Function.Name]
        if !exists {
            return "", fmt.Errorf("未知工具：%s", call.Function.Name)
        }
        
        // 执行工具
        result, err := tool.Execute(params)
        if err != nil {
            return "", fmt.Errorf("执行工具失败：%w", err)
        }
        
        results = append(results, fmt.Sprintf("%s: %+v", call.Function.Name, result))
    }
    
    // 6. 将工具结果反馈给 LLM，让它生成最终回复
    a.history = append(a.history, llm.Message{
        Role:    "assistant",
        Content: fmt.Sprintf("调用工具：%v", functionCalls),
    })
    
    a.history = append(a.history, llm.Message{
        Role:    "tool",
        Content: fmt.Sprintf("工具结果：%v", results),
    })
    
    // 7. 再次调用 LLM 生成自然语言回复
    finalResponse, err := a.llmClient.Chat(a.history)
    if err != nil {
        return "", err
    }
    
    // 8. 添加最终回复到历史
    a.history = append(a.history, llm.Message{
        Role:    "assistant",
        Content: finalResponse,
    })
    
    return finalResponse, nil
}

// 清空历史
func (a *Agent) ClearHistory() {
    a.history = []llm.Message{}
}
```

## 🚀 第四步：创建入口程序

```go
// main.go
package main

import (
    "fmt"
    "log"
    "os"
    
    "iot-agent/agent"
    "iot-agent/llm"
    "iot-agent/tools"
)

func main() {
    // 1. 初始化 LLM 客户端
    apiKey := os.Getenv("LLM_API_KEY")
    if apiKey == "" {
        log.Fatal("请设置环境变量 LLM_API_KEY")
    }
    
    llmClient := llm.NewClient(llm.Config{
        APIKey:  apiKey,
        BaseURL: "https://api.openai.com/v1", // 或国内 API 地址
        Model:   "gpt-3.5-turbo",
    })
    
    // 2. 初始化工具
    toolList := []tools.Tool{
        tools.NewDeviceTool(),
        tools.NewListDevicesTool(),
        tools.NewNotificationTool(),
    }
    
    // 3. 创建 Agent
    agent := agent.NewAgent(llmClient, toolList)
    
    // 4. 交互式对话
    fmt.Println("🤖 IoT Agent 已启动！输入 'quit' 退出")
    fmt.Println("试试问：'DEV-001 设备状态怎么样？' 或 '有哪些设备在线？'")
    fmt.Println()
    
    for {
        fmt.Print("👤 你：")
        var input string
        fmt.Scanln(&input)
        
        if input == "quit" || input == "exit" {
            break
        }
        
        response, err := agent.Chat(input)
        if err != nil {
            fmt.Printf("❌ 错误：%v\n", err)
            continue
        }
        
        fmt.Printf("🤖 Agent: %s\n\n", response)
    }
}
```

## ▶️ 运行测试

### 1. 设置环境变量

```bash
export LLM_API_KEY="your-api-key"
```

### 2. 运行

```bash
go run main.go
```

### 3. 测试对话

```
🤖 IoT Agent 已启动！输入 'quit' 退出
试试问：'DEV-001 设备状态怎么样？' 或 '有哪些设备在线？'

👤 你：DEV-001 设备状态怎么样？
🤖 Agent: DEV-001 设备（1 号楼空调）当前状态正常，温度为 26.5℃，在线。

👤 你：3 号楼空调温度多少？
🤖 Agent: 3 号楼空调（DEV-003）当前温度为 42.0℃，状态为警告。温度偏高，建议检查冷却系统。

👤 你：有哪些设备在线？
🤖 Agent: 当前有 2 台设备在线：
- DEV-001: 1 号楼空调
- DEV-002: 2 号楼空调
DEV-003（3 号楼空调）处于警告状态。

👤 你：给运维组发个通知，说 3 号楼空调温度过高
🤖 Agent: 已发送通知给运维组 [high]: 3 号楼空调（DEV-003）温度过高（42.0℃），请及时处理。
```

## 🔍 调试技巧

### 1. 打印完整对话历史

```go
func (a *Agent) Chat(userMessage string) (string, error) {
    fmt.Println("=== 对话历史 ===")
    for _, msg := range a.history {
        fmt.Printf("%s: %s\n", msg.Role, msg.Content)
    }
    // ...
}
```

### 2. 打印工具调用

```go
func (a *Agent) handleFunctionCalls(functionCalls []openai.FunctionCall) (string, error) {
    fmt.Println("=== 工具调用 ===")
    for _, call := range functionCalls {
        fmt.Printf("工具：%s, 参数：%s\n", call.Function.Name, call.Function.Arguments)
    }
    // ...
}
```

### 3. 模拟测试（不调用真实 API）

```go
// 创建 Mock LLM 客户端用于测试
type MockLLMClient struct{}

func (m *MockLLMClient) Chat(messages []llm.Message) (string, error) {
    return "这是模拟回复", nil
}
```

## 📝 核心要点

1. **工具定义要清晰** - 名称、描述、参数都要准确
2. **函数调用是关键** - LLM 决定调用什么工具
3. **历史对话很重要** - 保持上下文连贯
4. **错误处理要完善** - 工具执行可能失败

## 🎓 下一步

- [03-实战示例](03-examples.md) - 更多实际场景代码
- [IoT 集成](../04-iot-ai-integration/01-integration-patterns.md) - 与真实 IoT 平台对接

---

**阅读时间:** 30 分钟  
**难度:** ⭐⭐⭐☆☆  
**实践建议:** 跟着代码一步步实现，跑起来再修改
