# 快速开始

> 30 分钟搭建你的第一个 IoT AI Agent

## 🎯 目标

完成本教程后，你将拥有：
- 一个能回答设备问题的 AI Agent
- 理解基本原理
- 知道如何扩展

## 📋 前置条件

- Go 1.21+ 已安装
- 有 LLM API Key（豆包/文心一言/OpenAI 等）
- 基础 Go 知识

## 🚀 步骤

### 1. 创建项目（2 分钟）

```bash
mkdir iot-agent
cd iot-agent
go mod init iot-agent
```

### 2. 安装依赖（2 分钟）

```bash
go get github.com/sashabaranov/go-openai
go get github.com/gin-gonic/gin
```

### 3. 创建主程序（10 分钟）

创建 `main.go`：

```go
package main

import (
    "context"
    "fmt"
    "os"
    
    openai "github.com/sashabaranov/go-openai"
)

func main() {
    apiKey := os.Getenv("LLM_API_KEY")
    if apiKey == "" {
        fmt.Println("请设置环境变量 LLM_API_KEY")
        return
    }
    
    client := openai.NewClient(apiKey)
    
    // 模拟设备数据
    devices := map[string]string{
        "DEV-001": "1 号楼空调，温度 26℃，正常",
        "DEV-002": "2 号楼空调，温度 27℃，正常",
        "DEV-003": "3 号楼空调，温度 42℃，警告",
    }
    
    fmt.Println("🤖 IoT Agent 已启动！输入 'quit' 退出")
    
    for {
        fmt.Print("👤 你：")
        var input string
        fmt.Scanln(&input)
        
        if input == "quit" {
            break
        }
        
        // 构建 prompt
        prompt := fmt.Sprintf(`你是一个 IoT 设备助手。
设备列表：
%s

用户问题：%s

请根据设备信息回答问题。`,
            formatDevices(devices),
            input,
        )
        
        // 调用 LLM
        resp, err := client.CreateChatCompletion(
            context.Background(),
            openai.ChatCompletionRequest{
                Model: openai.GPT3Dot5Turbo,
                Messages: []openai.ChatCompletionMessage{
                    {Role: "user", Content: prompt},
                },
            },
        )
        if err != nil {
            fmt.Printf("❌ 错误：%v\n", err)
            continue
        }
        
        fmt.Printf("🤖 Agent: %s\n\n", resp.Choices[0].Message.Content)
    }
}

func formatDevices(devices map[string]string) string {
    result := ""
    for id, info := range devices {
        result += fmt.Sprintf("- %s: %s\n", id, info)
    }
    return result
}
```

### 4. 设置 API Key（1 分钟）

```bash
# Windows PowerShell
$env:LLM_API_KEY="your-api-key"

# 或添加到 .env 文件
```

### 5. 运行测试（5 分钟）

```bash
go run main.go
```

测试对话：
```
👤 你：DEV-001 状态怎么样？
🤖 Agent: DEV-001（1 号楼空调）当前温度 26℃，运行正常。

👤 你：哪个设备有问题？
🤖 Agent: DEV-003（3 号楼空调）温度 42℃，处于警告状态，建议检查。
```

### 6. 扩展功能（10 分钟+）

#### 添加设备查询工具

```go
// 在 main.go 中添加
func queryDevice(deviceID string) (string, error) {
    // 实际项目中这里查询数据库
    devices := map[string]string{
        "DEV-001": "正常",
        "DEV-002": "正常",
        "DEV-003": "警告",
    }
    
    if status, exists := devices[deviceID]; exists {
        return status, nil
    }
    return "", fmt.Errorf("设备不存在")
}
```

#### 添加 Web 界面

```go
import "github.com/gin-gonic/gin"

func main() {
    r := gin.Default()
    
    r.POST("/api/chat", func(c *gin.Context) {
        var req struct {
            Message string `json:"message"`
        }
        c.ShouldBindJSON(&req)
        
        response := chatWithAI(req.Message)
        
        c.JSON(200, gin.H{"reply": response})
    })
    
    r.Run(":8080")
}
```

## 📚 下一步

1. 阅读 [AI 基础](../01-ai-basics/01-what-is-ai.md)
2. 学习 [Agent 架构](../02-ai-agent/01-what-is-agent.md)
3. 查看 [完整示例](../03-go-agent-dev/03-examples.md)

## ❓ 常见问题

**Q: 用什么 LLM API？**
A: 国内推荐豆包、文心一言、通义千问。国际推荐 OpenAI、Anthropic。

**Q: 成本多少？**
A: GPT-3.5 约 $0.002/1K tokens，1000 次对话约 $1-2。

**Q: 数据安全问题？**
A: 敏感数据可本地部署模型，或使用私有化部署方案。

---

**完成时间:** 30 分钟  
**难度:** ⭐⭐☆☆☆
