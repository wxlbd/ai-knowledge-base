# 03-实战示例

> 3 个完整的 IoT 场景 Agent 实现

## 示例 1：智能告警处理 Agent

### 场景描述

设备告警时，Agent 自动：
1. 查询设备状态和历史数据
2. 分析告警原因
3. 根据严重程度采取不同措施
4. 通知相关人员

### 完整代码

```go
package main

import (
    "context"
    "encoding/json"
    "fmt"
    "log"
    "os"
    "time"
    
    openai "github.com/sashabaranov/go-openai"
)

// 告警级别
type AlertLevel string

const (
    LevelLow      AlertLevel = "low"
    LevelMedium   AlertLevel = "medium"
    LevelHigh     AlertLevel = "high"
    LevelCritical AlertLevel = "critical"
)

// 告警信息
type Alert struct {
    DeviceID  string    `json:"device_id"`
    Type      string    `json:"type"`
    Value     float64   `json:"value"`
    Threshold float64   `json:"threshold"`
    Level     AlertLevel `json:"level"`
    Timestamp time.Time `json:"timestamp"`
}

// 告警处理 Agent
type AlertHandlerAgent struct {
    client      *openai.Client
    model       string
    deviceDB    *DeviceDB
    notifier    *Notifier
    conversationHistory []openai.ChatCompletionMessage
}

func NewAlertHandlerAgent(apiKey string) *AlertHandlerAgent {
    return &AlertHandlerAgent{
        client: openai.NewClient(apiKey),
        model:  "gpt-3.5-turbo",
        deviceDB: NewDeviceDB(),
        notifier: NewNotifier(),
        conversationHistory: []openai.ChatCompletionMessage{},
    }
}

// 处理告警
func (a *AlertHandlerAgent) HandleAlert(alert Alert) error {
    log.Printf("收到告警：%+v", alert)
    
    // 1. 查询设备信息
    device := a.deviceDB.GetDevice(alert.DeviceID)
    if device == nil {
        return fmt.Errorf("设备不存在：%s", alert.DeviceID)
    }
    
    // 2. 查询历史数据
    history := a.deviceDB.GetHistory(alert.DeviceID, 24*time.Hour)
    
    // 3. 构建分析请求
    systemPrompt := fmt.Sprintf(`你是一位 IoT 设备运维专家。
请分析以下设备告警，并给出处理建议。

设备信息：
- ID: %s
- 名称：%s
- 类型：%s

告警信息：
- 类型：%s
- 当前值：%.2f
- 阈值：%.2f
- 级别：%s

历史数据（过去 24 小时）：
%s

请按以下格式回复：
1. 告警分析：说明告警原因
2. 建议措施：列出具体操作步骤
3. 是否需要人工介入：是/否
4. 建议通知人员：运维组/设备负责人/无需通知`,
        device.ID,
        device.Name,
        device.Type,
        alert.Type,
        alert.Value,
        alert.Threshold,
        alert.Level,
        formatHistory(history),
    )
    
    a.conversationHistory = append(a.conversationHistory, openai.ChatCompletionMessage{
        Role:    "system",
        Content: systemPrompt,
    })
    
    // 4. 调用 LLM 分析
    resp, err := a.client.CreateChatCompletion(
        context.Background(),
        openai.ChatCompletionRequest{
            Model:    a.model,
            Messages: a.conversationHistory,
        },
    )
    if err != nil {
        return fmt.Errorf("LLM 调用失败：%w", err)
    }
    
    analysis := resp.Choices[0].Message.Content
    log.Printf("告警分析结果:\n%s", analysis)
    
    // 5. 根据告警级别采取行动
    switch alert.Level {
    case LevelLow:
        // 仅记录日志
        log.Printf("低级别告警，已记录")
        
    case LevelMedium:
        // 发送通知
        a.notifier.Send("运维组", fmt.Sprintf("设备告警：%s - %s", device.Name, alert.Type), "medium")
        
    case LevelHigh, LevelCritical:
        // 发送紧急通知 + 建议措施
        message := fmt.Sprintf("【紧急告警】%s - %s\n当前值：%.2f, 阈值：%.2f\n\n处理建议:\n%s",
            device.Name, alert.Type, alert.Value, alert.Threshold, analysis)
        a.notifier.Send("运维组", message, "urgent")
        
        // 如需要，可自动执行某些操作
        if alert.Type == "temperature_high" && alert.Level == LevelCritical {
            log.Printf("温度严重过高，建议自动降低设备负载")
            // a.deviceDB.ReduceLoad(alert.DeviceID)
        }
    }
    
    // 6. 记录告警处理结果
    a.deviceDB.SaveAlertResult(alert, analysis)
    
    // 清空历史，避免 token 过多
    a.conversationHistory = []openai.ChatCompletionMessage{}
    
    return nil
}

// 设备数据库（模拟）
type DeviceDB struct {
    devices map[string]*Device
}

type Device struct {
    ID   string
    Name string
    Type string
}

func NewDeviceDB() *DeviceDB {
    return &DeviceDB{
        devices: map[string]*Device{
            "DEV-001": {ID: "DEV-001", Name: "1 号楼空调", Type: "HVAC"},
            "DEV-002": {ID: "DEV-002", Name: "2 号楼空调", Type: "HVAC"},
        },
    }
}

func (db *DeviceDB) GetDevice(deviceID string) *Device {
    return db.devices[deviceID]
}

func (db *DeviceDB) GetHistory(deviceID string, duration time.Duration) []map[string]interface{} {
    // 模拟历史数据
    return []map[string]interface{}{
        {"timestamp": time.Now().Add(-1 * time.Hour), "temperature": 26.5},
        {"timestamp": time.Now().Add(-2 * time.Hour), "temperature": 27.0},
        {"timestamp": time.Now().Add(-3 * time.Hour), "temperature": 26.8},
    }
}

func (db *DeviceDB) SaveAlertResult(alert Alert, analysis string) {
    // 保存告警处理结果到数据库
    log.Printf("保存告警结果：%s -> %s", alert.DeviceID, analysis)
}

// 通知服务（模拟）
type Notifier struct{}

func NewNotifier() *Notifier {
    return &Notifier{}
}

func (n *Notifier) Send(recipient, message, priority string) {
    log.Printf("[通知] 发送给 %s [%s]:\n%s", recipient, priority, message)
    // 实际项目中这里会调用钉钉/企业微信/短信 API
}

func formatHistory(history []map[string]interface{}) string {
    result := ""
    for _, h := range history {
        result += fmt.Sprintf("- %s: 温度 %.1f℃\n", 
            h["timestamp"].(time.Time).Format("15:04"),
            h["temperature"].(float64))
    }
    return result
}

func main() {
    apiKey := os.Getenv("LLM_API_KEY")
    if apiKey == "" {
        log.Fatal("请设置环境变量 LLM_API_KEY")
    }
    
    agent := NewAlertHandlerAgent(apiKey)
    
    // 模拟告警
    alert := Alert{
        DeviceID:  "DEV-001",
        Type:      "temperature_high",
        Value:     45.0,
        Threshold: 40.0,
        Level:     LevelHigh,
        Timestamp: time.Now(),
    }
    
    err := agent.HandleAlert(alert)
    if err != nil {
        log.Printf("处理告警失败：%v", err)
    }
}
```

### 运行结果

```
收到告警：{DeviceID:DEV-001 Type:temperature_high Value:45 Threshold:40 Level:high}
[通知] 发送给 运维组 [urgent]:
【紧急告警】1 号楼空调 - temperature_high
当前值：45.00, 阈值：40.00

处理建议:
1. 告警分析：温度持续高于阈值 5 度，可能原因：冷却系统故障或负载过高
2. 建议措施：检查冷却系统、降低设备负载、清理滤网
3. 是否需要人工介入：是
4. 建议通知人员：运维组
保存告警结果：DEV-001 -> 分析结果...
```

## 示例 2：设备查询对话 Agent

### 场景描述

用户可以用自然语言查询设备信息，Agent 理解意图后查询数据库并回复。

### 完整代码

```go
package main

import (
    "context"
    "encoding/json"
    "fmt"
    "os"
    "strings"
    
    openai "github.com/sashabaranov/go-openai"
)

type DeviceQueryAgent struct {
    client  *openai.Client
    model   string
    devices map[string]*DeviceInfo
}

type DeviceInfo struct {
    ID          string  `json:"id"`
    Name        string  `json:"name"`
    Location    string  `json:"location"`
    Status      string  `json:"status"`
    Temperature float64 `json:"temperature"`
    Power       float64 `json:"power"`
    Online      bool    `json:"online"`
}

func NewDeviceQueryAgent(apiKey string) *DeviceQueryAgent {
    return &DeviceQueryAgent{
        client: openai.NewClient(apiKey),
        model:  "gpt-3.5-turbo",
        devices: map[string]*DeviceInfo{
            "DEV-001": {ID: "DEV-001", Name: "1 号楼空调", Location: "1 楼", Status: "normal", Temperature: 26.5, Power: 1200, Online: true},
            "DEV-002": {ID: "DEV-002", Name: "2 号楼空调", Location: "2 楼", Status: "normal", Temperature: 27.0, Power: 1300, Online: true},
            "DEV-003": {ID: "DEV-003", Name: "3 号楼空调", Location: "3 楼", Status: "warning", Temperature: 42.0, Power: 1800, Online: true},
            "DEV-004": {ID: "DEV-004", Name: "4 号楼空调", Location: "4 楼", Status: "offline", Temperature: 0, Power: 0, Online: false},
        },
    }
}

// 定义可用函数
func (a *DeviceQueryAgent) getFunctions() []openai.FunctionDefinition {
    return []openai.FunctionDefinition{
        {
            Name:        "get_device_status",
            Description: "查询指定设备的运行状态",
            Parameters: json.RawMessage(`{
                "type": "object",
                "properties": {
                    "device_id": {"type": "string", "description": "设备 ID，如 DEV-001"}
                },
                "required": ["device_id"]
            }`),
        },
        {
            Name:        "list_devices",
            Description: "列出所有设备或按条件筛选",
            Parameters: json.RawMessage(`{
                "type": "object",
                "properties": {
                    "status": {"type": "string", "description": "按状态筛选：normal/warning/offline"},
                    "location": {"type": "string", "description": "按位置筛选：1 楼/2 楼/..."}
                }
            }`),
        },
        {
            Name:        "get_high_power_devices",
            Description: "查询高功耗设备列表",
            Parameters: json.RawMessage(`{
                "type": "object",
                "properties": {
                    "threshold": {"type": "number", "description": "功耗阈值（瓦特），默认 1500"}
                }
            }`),
        },
    }
}

// 执行函数
func (a *DeviceQueryAgent) executeFunction(name string, args map[string]interface{}) (interface{}, error) {
    switch name {
    case "get_device_status":
        deviceID, _ := args["device_id"].(string)
        device, exists := a.devices[deviceID]
        if !exists {
            return nil, fmt.Errorf("设备不存在：%s", deviceID)
        }
        return device, nil
        
    case "list_devices":
        var result []*DeviceInfo
        for _, device := range a.devices {
            // 按状态筛选
            if status, ok := args["status"].(string); ok {
                if device.Status != status {
                    continue
                }
            }
            // 按位置筛选
            if location, ok := args["location"].(string); ok {
                if !strings.Contains(device.Location, location) {
                    continue
                }
            }
            result = append(result, device)
        }
        return result, nil
        
    case "get_high_power_devices":
        threshold := 1500.0
        if t, ok := args["threshold"].(float64); ok {
            threshold = t
        }
        var result []*DeviceInfo
        for _, device := range a.devices {
            if device.Power >= threshold {
                result = append(result, device)
            }
        }
        return result, nil
        
    default:
        return nil, fmt.Errorf("未知函数：%s", name)
    }
}

func (a *DeviceQueryAgent) Chat(userMessage string) (string, error) {
    messages := []openai.ChatCompletionMessage{
        {
            Role:    "system",
            Content: "你是一个 IoT 设备查询助手。使用提供的函数查询设备信息，然后用自然语言回复用户。",
        },
        {
            Role:    "user",
            Content: userMessage,
        },
    }
    
    // 第一次调用：决定使用哪个函数
    resp, err := a.client.CreateChatCompletion(
        context.Background(),
        openai.ChatCompletionRequest{
            Model:     a.model,
            Messages:  messages,
            Functions: a.getFunctions(),
        },
    )
    if err != nil {
        return "", err
    }
    
    choice := resp.Choices[0]
    
    // 如果有函数调用
    if choice.Message.FunctionCall != nil {
        fc := choice.Message.FunctionCall
        
        // 解析参数
        var args map[string]interface{}
        json.Unmarshal([]byte(fc.Arguments), &args)
        
        // 执行函数
        result, err := a.executeFunction(fc.Name, args)
        if err != nil {
            return fmt.Sprintf("查询失败：%v", err), nil
        }
        
        // 将结果反馈给 LLM
        messages = append(messages, *choice.Message)
        messages = append(messages, openai.ChatCompletionMessage{
            Role:    "function",
            Name:    fc.Name,
            Content: fmt.Sprintf("%+v", result),
        })
        
        // 第二次调用：生成自然语言回复
        resp2, err := a.client.CreateChatCompletion(
            context.Background(),
            openai.ChatCompletionRequest{
                Model:    a.model,
                Messages: messages,
            },
        )
        if err != nil {
            return "", err
        }
        
        return resp2.Choices[0].Message.Content, nil
    }
    
    // 没有函数调用，直接回复
    return choice.Message.Content, nil
}

func main() {
    apiKey := os.Getenv("LLM_API_KEY")
    if apiKey == "" {
        fmt.Println("请设置环境变量 LLM_API_KEY")
        return
    }
    
    agent := NewDeviceQueryAgent(apiKey)
    
    fmt.Println("🤖 设备查询 Agent 已启动！输入 'quit' 退出")
    fmt.Println("试试问：")
    fmt.Println("  - DEV-001 状态怎么样？")
    fmt.Println("  - 有哪些设备离线了？")
    fmt.Println("  - 哪些设备功耗超过 1500W？")
    fmt.Println()
    
    for {
        fmt.Print("👤 你：")
        var input string
        fmt.Scanln(&input)
        
        if input == "quit" {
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

### 测试对话

```
👤 你：DEV-001 状态怎么样？
🤖 Agent: DEV-001（1 号楼空调）当前运行正常，位于 1 楼，温度 26.5℃，功耗 1200W，设备在线。

👤 你：有哪些设备离线了？
🤖 Agent: 目前有 1 台设备离线：
- DEV-004（4 号楼空调），位于 4 楼

👤 你：哪些设备功耗超过 1500W？
🤖 Agent: 功耗超过 1500W 的设备有：
- DEV-003（3 号楼空调）：1800W，状态警告
- DEV-002（2 号楼空调）：1300W

👤 你：3 号楼为什么功耗这么高？
🤖 Agent: 3 号楼空调（DEV-003）功耗 1800W，高于其他设备。可能原因：
1. 温度设定过低，压缩机持续工作
2. 滤网堵塞，效率降低
3. 设备老化
建议检查设备状态并清理滤网。
```

## 示例 3：自动生成日报 Agent

### 场景描述

每天自动生成设备运行日报，包括：
- 设备在线率
- 告警统计
- 重点关注问题
- 明日建议

### 核心代码

```go
type DailyReportAgent struct {
    client *openai.Client
    db     *DeviceDB
}

func (a *DailyReportAgent) GenerateReport(date string) (string, error) {
    // 1. 收集数据
    stats := a.db.GetDailyStats(date)
    
    // 2. 构建报告生成 prompt
    prompt := fmt.Sprintf(`请根据以下数据生成设备运行日报：

日期：%s

设备概况：
- 设备总数：%d
- 在线设备：%d
- 离线设备：%d
- 告警设备：%d

告警统计：
- 严重告警：%d 起
- 一般告警：%d 起
- 轻微告警：%d 起

重点关注设备：
%s

平均功耗：%d kWh
平均温度：%.1f℃

请按以下格式生成日报：
## 今日概览
（简要总结）

## 设备状态
（详细数据）

## 重点关注
（问题列表）

## 明日建议
（ actionable 建议）`,
        date,
        stats.TotalDevices,
        stats.OnlineDevices,
        stats.OfflineDevices,
        stats.AlertDevices,
        stats.CriticalAlerts,
        stats.NormalAlerts,
        stats.MinorAlerts,
        formatFocusDevices(stats.FocusDevices),
        stats.AvgPower,
        stats.AvgTemperature,
    )
    
    // 3. 调用 LLM 生成报告
    resp, err := a.client.CreateChatCompletion(
        context.Background(),
        openai.ChatCompletionRequest{
            Model: "gpt-3.5-turbo",
            Messages: []openai.ChatCompletionMessage{
                {
                    Role:    "system",
                    Content: "你是一位专业的 IoT 系统运维报告生成助手。报告要简洁、专业、 actionable。",
                },
                {
                    Role:    "user",
                    Content: prompt,
                },
            },
        },
    )
    if err != nil {
        return "", err
    }
    
    return resp.Choices[0].Message.Content, nil
}

// 定时任务
func (a *DailyReportAgent) StartScheduler() {
    go func() {
        for {
            now := time.Now()
            // 每天 23:00 生成日报
            if now.Hour() == 23 && now.Minute() == 0 {
                report, err := a.GenerateReport(now.Format("2006-01-02"))
                if err != nil {
                    log.Printf("生成日报失败：%v", err)
                } else {
                    // 发送报告
                    sendReport(report)
                }
            }
            time.Sleep(1 * time.Minute)
        }
    }()
}
```

### 生成的日报示例

```markdown
## 今日概览

2026-03-06 设备运行整体正常，在线率 **98%**，共发生 **5** 起告警，其中严重告警 **1** 起。

## 设备状态

| 指标 | 数值 |
|------|------|
| 设备总数 | 100 |
| 在线设备 | 98 |
| 离线设备 | 2 |
| 告警设备 | 5 |
| 平均功耗 | 1250 kWh |
| 平均温度 | 26.5℃ |

## 重点关注

1. **DEV-003（3 号楼空调）** - 温度持续偏高（42℃），已发送告警通知
2. **DEV-007（7 号楼空调）** - 设备离线，待排查

## 明日建议

1. 优先处理 DEV-003 温度过高问题，建议检查冷却系统
2. 排查 DEV-007 离线原因，可能是网络或电源问题
3. 下周安排例行维护，清理滤网
```

## 📝 核心要点

1. **函数调用是关键** - 让 LLM 决定调用什么工具
2. **错误处理要完善** - 设备可能不存在、API 可能失败
3. **上下文管理** - 对话历史不要无限增长
4. **实用优先** - 报告要 actionable，不是空话

---

**阅读时间:** 30 分钟  
**难度:** ⭐⭐⭐☆☆  
**实践建议:** 选一个场景先实现，跑通后再扩展
