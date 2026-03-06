# 01-Go AI 生态

> 10 分钟了解 Go 语言 AI 开发工具和框架

## 🎯 为什么用 Go 开发 AI Agent？

### Go 的优势

| 优势 | 说明 | 对 AI Agent 的意义 |
|------|------|------------------|
| **并发强** | goroutine 轻量级并发 | 同时处理多个 Agent 任务 |
| **性能好** | 编译型语言，执行快 | 低延迟响应 |
| **部署简单** | 单二进制文件 | 一键部署到服务器 |
| **生态成熟** | Web、数据库、网络库丰富 | IoT 平台集成方便 |
| **学习曲线平缓** | 语法简洁 | 团队上手快 |

### Go 的局限

| 局限 | 说明 | 应对方式 |
|------|------|---------|
| **AI 库较少** | 不如 Python 丰富 | 调用 Python 服务或使用 API |
| **数据科学弱** | 数据分析库少 | 专注 Agent 逻辑，数据处理用其他服务 |

**结论：** Go 适合做 Agent 编排和系统集成，不适合做模型训练

## 🛠️ Go AI 开发工具链

### 1. LLM 客户端库

#### langchaingo（推荐）
```bash
go get github.com/tmc/langchaingo
```

**特点：**
- LangChain 的 Go 版本
- 支持多种 LLM（OpenAI、Azure、本地模型）
- 内置 Agent、Chain、Memory 等组件
- 活跃维护

**示例：**
```go
package main

import (
    "context"
    "fmt"
    "github.com/tmc/langchaingo/llms"
    "github.com/tmc/langchaingo/llms/openai"
)

func main() {
    llm, _ := openai.New()
    completion, _ := llms.GenerateFromSinglePrompt(
        context.Background(),
        llm,
        "你好，请自我介绍",
    )
    fmt.Println(completion)
}
```

#### go-openai
```bash
go get github.com/sashabaranov/go-openai
```

**特点：**
- OpenAI API 官方 Go SDK
- 轻量、稳定
- 仅支持 OpenAI/兼容 API

**示例：**
```go
package main

import (
    "context"
    "fmt"
    openai "github.com/sashabaranov/go-openai"
)

func main() {
    client := openai.NewClient("your-api-key")
    resp, _ := client.CreateChatCompletion(
        context.Background(),
        openai.ChatCompletionRequest{
            Model: openai.GPT3Dot5Turbo,
            Messages: []openai.ChatCompletionMessage{
                {Role: "user", Content: "Hello!"},
            },
        },
    )
    fmt.Println(resp.Choices[0].Message.Content)
}
```

#### go-cohere
```bash
go get github.com/cohere-ai/cohere-go
```

**特点：**
- Cohere API 客户端
- 适合文本生成任务

### 2. 向量数据库（用于记忆检索）

#### chromem-go
```bash
go get github.com/philippgille/chromem-go
```

**特点：**
- 轻量级向量数据库
- 支持语义搜索
- 适合 Agent 记忆

**示例：**
```go
package main

import (
    "github.com/philippgille/chromem-go"
)

func main() {
    db := chromem.NewMemoryDB()
    
    // 添加文档到记忆
    db.AddDocument(chromem.Document{
        ID:      "doc1",
        Content: "设备温度超过 40 度需要检查冷却系统",
        Metadata: map[string]string{"category": "maintenance"},
    })
    
    // 语义搜索
    results := db.SimilaritySearch("温度过高怎么办", 3, nil)
    for _, r := range results {
        println(r.Document.Content)
    }
}
```

#### pgvector（PostgreSQL 扩展）
```bash
# 使用 go-pg 或 gorm 配合 pgvector
```

**特点：**
- 生产级向量搜索
- 与现有 PostgreSQL 集成
- 适合大规模应用

### 3. 工具调用框架

#### go-function-calling
```bash
go get github.com/invopop/jsonschema
```

**用途：** 生成 JSON Schema，用于 LLM 函数调用

**示例：**
```go
package main

import (
    "github.com/invopop/jsonschema"
)

type GetWeatherParams struct {
    Location string `json:"location" jsonschema:"description=城市名称"`
    Date     string `json:"date" jsonschema:"description=日期"`
}

func main() {
    schema := jsonschema.Reflect(&GetWeatherParams{})
    // 将 schema 传给 LLM，让它生成符合格式的参数
}
```

### 4. HTTP/Web 框架（用于 API 集成）

#### Gin（推荐）
```bash
go get github.com/gin-gonic/gin
```

**示例：**
```go
package main

import "github.com/gin-gonic/gin"

func main() {
    r := gin.Default()
    
    r.POST("/api/agent/chat", func(c *gin.Context) {
        var req ChatRequest
        c.ShouldBindJSON(&req)
        
        // 调用 Agent 处理
        response := agent.Handle(req.Message)
        
        c.JSON(200, gin.H{
            "reply": response,
        })
    })
    
    r.Run(":8080")
}
```

#### Echo
```bash
go get github.com/labstack/echo/v4
```

### 5. 数据库 ORM

#### GORM
```bash
go get gorm.io/gorm
```

**示例：**
```go
package main

import "gorm.io/gorm"

type Device struct {
    ID     string `gorm:"primaryKey"`
    Name   string
    Status string
}

func main() {
    db, _ := gorm.Open(sqlite.Open("iot.db"), &gorm.Config{})
    
    // Agent 查询设备
    var device Device
    db.First(&device, "device_id = ?", "DEV-001")
}
```

## 🔌 国内 LLM API 接入

### 豆包 API（字节）

```go
package main

import (
    "bytes"
    "encoding/json"
    "net/http"
)

type DoubaoClient struct {
    APIKey     string
    Endpoint   string
}

type ChatRequest struct {
    Model    string    `json:"model"`
    Messages []Message `json:"messages"`
}

type Message struct {
    Role    string `json:"role"`
    Content string `json:"content"`
}

func (c *DoubaoClient) Chat(prompt string) (string, error) {
    req := ChatRequest{
        Model: "doubao-pro-4k",
        Messages: []Message{
            {Role: "user", Content: prompt},
        },
    }
    
    body, _ := json.Marshal(req)
    httpReq, _ := http.NewRequest("POST", c.Endpoint, bytes.NewBuffer(body))
    httpReq.Header.Set("Authorization", "Bearer "+c.APIKey)
    httpReq.Header.Set("Content-Type", "application/json")
    
    client := &http.Client{}
    resp, err := client.Do(httpReq)
    if err != nil {
        return "", err
    }
    defer resp.Body.Close()
    
    // 解析响应...
    return "回复内容", nil
}
```

### 文心一言 API（百度）

```go
type WenxinClient struct {
    APIKey     string
    SecretKey  string
    AccessToken string
}

func (c *WenxinClient) Chat(prompt string) (string, error) {
    // 1. 获取 Access Token
    // 2. 调用聊天 API
    // 3. 返回结果
}
```

### 通义千问 API（阿里）

```go
type QwenClient struct {
    APIKey   string
    Endpoint string // https://dashscope.aliyuncs.com/api/v1/
}
```

### 智谱 AI API

```go
type ZhipuClient struct {
    APIKey string
}
```

## 📦 推荐技术栈

### 入门级（快速开始）

```go
// go.mod
require (
    github.com/sashabaranov/go-openai v1.27.0  // LLM 客户端
    github.com/gin-gonic/gin v1.9.0            // Web 框架
    gorm.io/gorm v1.25.0                       // 数据库 ORM
)
```

**适用场景：** 简单 Agent，调用 API 即可

### 进阶级（生产环境）

```go
// go.mod
require (
    github.com/tmc/langchaingo v0.1.0          // Agent 框架
    github.com/philippgille/chromem-go v0.3.0  // 向量数据库
    github.com/gin-gonic/gin v1.9.0            // Web 框架
    gorm.io/gorm v1.25.0                       // 数据库 ORM
    github.com/redis/go-redis/v9 v9.0.0        // 缓存
    go.uber.org/zap v1.26.0                    // 日志
)
```

**适用场景：** 复杂 Agent，需要记忆、工具调用等

### 企业级（IoT 平台集成）

```go
// go.mod
require (
    github.com/tmc/langchaingo v0.1.0          // Agent 框架
    github.com/gopcua/opcua v0.3.0             // IoT 协议
    github.com/eclipse/paho.mqtt.golang v1.4.0 // MQTT
    github.com/segmentio/kafka-go v0.4.0       // 消息队列
    github.com/prometheus/client_golang v1.17.0// 监控
    // ... 其他 IoT 相关库
)
```

**适用场景：** 与现有 IoT 平台深度集成

## 🚀 快速开始模板

### 项目结构

```
ai-agent/
├── cmd/
│   └── agent/
│       └── main.go          # 入口
├── internal/
│   ├── agent/
│   │   ├── agent.go         # Agent 核心
│   │   ├── planner.go       # 规划器
│   │   └── executor.go      # 执行器
│   ├── tools/
│   │   ├── tool.go          # 工具接口
│   │   ├── device_tool.go   # 设备工具
│   │   └── api_tool.go      # API 工具
│   ├── memory/
│   │   ├── memory.go        # 记忆系统
│   │   └── vector.go        # 向量检索
│   └── llm/
│       ├── client.go        # LLM 客户端
│       └── doubao.go        # 豆包实现
├── pkg/
│   └── config/
│       └── config.go        # 配置
├── go.mod
└── go.sum
```

### 最小可行 Agent

```go
// cmd/agent/main.go
package main

import (
    "context"
    "fmt"
    openai "github.com/sashabaranov/go-openai"
)

type SimpleAgent struct {
    client *openai.Client
}

func NewAgent(apiKey string) *SimpleAgent {
    return &SimpleAgent{
        client: openai.NewClient(apiKey),
    }
}

func (a *SimpleAgent) Chat(prompt string) (string, error) {
    resp, err := a.client.CreateChatCompletion(
        context.Background(),
        openai.ChatCompletionRequest{
            Model: openai.GPT3Dot5Turbo,
            Messages: []openai.ChatCompletionMessage{
                {Role: "user", Content: prompt},
            },
        },
    )
    if err != nil {
        return "", err
    }
    return resp.Choices[0].Message.Content, nil
}

func main() {
    agent := NewAgent("your-api-key")
    reply, _ := agent.Chat("你好")
    fmt.Println(reply)
}
```

## 📝 核心要点

1. **langchaingo 是首选** - 功能全，生态好
2. **国内 API 需自己封装** - 没有官方 Go SDK，用 HTTP 调用
3. **向量数据库很重要** - 用于 Agent 记忆和知识检索
4. **从简单开始** - 先跑通 API 调用，再加复杂功能

## 🎓 下一步

- [02-构建 Agent](02-building-agent.md) - 从零实现一个 Agent
- [03-实战示例](03-examples.md) - 完整代码示例

## 📚 参考资料

- [langchaingo 文档](https://github.com/tmc/langchaingo)
- [Go OpenAI](https://github.com/sashabaranov/go-openai)
- [豆包 API 文档](https://www.volcengine.com/docs/82379)

---

**阅读时间:** 10 分钟  
**难度:** ⭐⭐☆☆☆
