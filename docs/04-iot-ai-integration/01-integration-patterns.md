# 01-IoT 平台 AI 集成模式

> 15 分钟了解如何将 AI 集成到现有 IoT 平台

## 🎯 集成原则

### 1. 渐进式集成

```
阶段 1: AI 辅助分析（只读）
   ↓
阶段 2: AI 建议 + 人工确认
   ↓
阶段 3: 部分自动化（低风险操作）
   ↓
阶段 4: 全面智能化管理
```

### 2. 安全优先

- 重要操作必须人工确认
- 设置权限边界
- 保留人工接管能力

### 3. 可解释性

- AI 决策要有依据
- 关键判断要能追溯
- 便于调试和优化

## 🏗️ 集成架构

### 架构 1: 旁路分析模式（推荐起点）

```
┌─────────────┐     ┌─────────────┐
│  IoT 平台    │────▶│   数据同步   │
│  (现有)     │     │  (MQTT/Kafka)│
└─────────────┘     └──────┬──────┘
                           │
                           ▼
                    ┌─────────────┐
                    │   AI Agent   │
                    │  (只读分析)  │
                    └──────┬──────┘
                           │
                           ▼
                    ┌─────────────┐
                    │  分析结果    │
                    │  (通知/报告) │
                    └─────────────┘
```

**特点：**
- ✅ 不影响现有系统
- ✅ 风险最低
- ✅ 快速上线
- ❌ 不能自动执行

**适用场景：**
- 智能告警分析
- 自动生成报告
- 设备异常检测
- 用户问答助手

**实现示例：**

```go
// 1. 订阅 IoT 平台数据
func (a *Agent) SubscribeToIoTData() {
    mqttClient.Subscribe("iot/devices/+/data", func(msg mqtt.Message) {
        var data DeviceData
        json.Unmarshal(msg.Payload(), &data)
        
        // AI 分析
        analysis := a.Analyze(data)
        
        // 发送通知（不执行操作）
        if analysis.HasIssue {
            a.SendNotification(analysis)
        }
    })
}

// 2. 提供查询 API
func (a *Agent) SetupQueryAPI() {
    gin.POST("/api/ai/query", func(c *gin.Context) {
        var req QueryRequest
        c.ShouldBindJSON(&req)
        
        // AI 回答用户问题
        response := a.Answer(req.Question)
        
        c.JSON(200, gin.H{"reply": response})
    })
}
```

### 架构 2: 建议 + 确认模式

```
┌─────────────┐
│  IoT 平台    │
└──────┬──────┘
       │
       ▼
┌─────────────┐     ┌─────────────┐
│   AI Agent   │────▶│  建议生成    │
│  (分析 + 建议) │     │  (待确认)   │
└─────────────┘     └──────┬──────┘
                           │
                           ▼
                    ┌─────────────┐
                    │  人工确认    │
                    │  (审批/拒绝) │
                    └──────┬──────┘
                           │
              ┌────────────┴────────────┐
              │                         │
              ▼                         ▼
       ┌─────────────┐          ┌─────────────┐
       │  自动执行    │          │  记录原因    │
       │  (如批准)    │          │  (如拒绝)    │
       └─────────────┘          └─────────────┘
```

**特点：**
- ✅ AI 可以参与决策
- ✅ 人工保留最终控制权
- ✅ 积累审批数据用于优化
- ❌ 需要审批流程支持

**适用场景：**
- 设备参数调整
- 维护工单生成
- 告警级别判定
- 资源调度建议

**实现示例：**

```go
type ApprovalRequest struct {
    ID          string    `json:"id"`
    Action      string    `json:"action"`
    Reason      string    `json:"reason"`
    SuggestedBy string    `json:"suggested_by"` // AI
    Status      string    `json:"status"`       // pending/approved/rejected
    CreatedAt   time.Time `json:"created_at"`
}

func (a *Agent) SuggestAction(suggestion Suggestion) error {
    // 创建审批请求
    request := &ApprovalRequest{
        ID:          generateID(),
        Action:      suggestion.Action,
        Reason:      suggestion.Reason,
        SuggestedBy: "AI Agent",
        Status:      "pending",
        CreatedAt:   time.Now(),
    }
    
    // 保存到数据库
    a.db.Save(request)
    
    // 通知审批人
    a.notifier.Send("运维负责人", 
        fmt.Sprintf("AI 建议：%s\n原因：%s\n请审批", suggestion.Action, suggestion.Reason),
        "medium")
    
    return nil
}

// 审批通过后执行
func (a *Agent) ExecuteApprovedAction(requestID string) error {
    request := a.db.GetRequest(requestID)
    if request.Status != "approved" {
        return fmt.Errorf("未批准")
    }
    
    // 执行操作
    return a.executeAction(request.Action)
}
```

### 架构 3: 深度集成模式

```
┌─────────────────────────────────────────┐
│           IoT 平台 (现有)                │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐ │
│  │ 设备管理 │  │ 告警系统 │  │ 数据报表 │ │
│  └────┬────┘  └────┬────┘  └────┬────┘ │
│       │            │            │       │
│       └────────────┼────────────┘       │
│                    │                    │
│             ┌──────▼──────┐             │
│             │  AI Agent    │             │
│             │  (深度集成)  │             │
│             └──────┬──────┘             │
│                    │                    │
│       ┌────────────┼────────────┐       │
│       │            │            │       │
│  ┌────▼────┐  ┌────▼────┐  ┌────▼────┐ │
│  │智能告警 │  │自动调节 │  │预测维护 │ │
│  └─────────┘  └─────────┘  └─────────┘ │
└─────────────────────────────────────────┘
```

**特点：**
- ✅ AI 深度参与业务流程
- ✅ 自动化程度高
- ✅ 用户体验好
- ❌ 集成复杂度高
- ❌ 需要充分测试

**适用场景：**
- 成熟 AI 应用后
- 高价值场景
- 有充分测试和监控

## 🔌 具体集成点

### 集成点 1: 智能告警

**传统方式：**
```go
if temperature > threshold {
    sendAlert()
}
```

**AI 增强：**
```go
// AI 分析是否需要告警
analysis := aiAgent.Analyze(DeviceData{
    Temperature: temperature,
    History:     getHistory(deviceID),
    Context:     getContext(deviceID),
})

if analysis.ShouldAlert {
    sendAlert(Alert{
        Level:   analysis.Level,      // AI 判定级别
        Reason:  analysis.Reason,     // AI 分析原因
        Suggestion: analysis.Suggestion, // AI 建议措施
    })
}
```

**效果对比：**

| 指标 | 传统方式 | AI 增强 |
|------|---------|--------|
| 误报率 | 30% | 5% |
| 漏报率 | 10% | 2% |
| 平均响应时间 | 30 分钟 | 5 分钟 |
| 人工处理时间 | 20 分钟/起 | 5 分钟/起 |

### 集成点 2: 用户问答

**传统方式：**
- 用户查文档
- 用户提工单
- 客服人工回复

**AI 增强：**
```go
// Web 界面集成
gin.POST("/api/ask", func(c *gin.Context) {
    var req struct {
        Question string `json:"question"`
        UserID   string `json:"user_id"`
    }
    c.ShouldBindJSON(&req)
    
    // AI 回答
    answer := aiAgent.Answer(req.Question)
    
    c.JSON(200, gin.H{
        "answer": answer,
        "sources": answer.Sources, // 引用来源
    })
})

// 支持的问题类型：
// - 设备状态查询："3 号楼空调怎么了？"
// - 故障排查："设备离线怎么办？"
// - 数据统计："上周告警有多少？"
// - 操作指导："如何重启设备？"
```

### 集成点 3: 自动报告

**传统方式：**
- 人工整理数据
- 人工写报告
- 耗时耗力

**AI 增强：**
```go
// 定时任务生成日报
cron.AddFunc("0 23 * * *", func() {
    report := aiAgent.GenerateDailyReport()
    
    // 发送到钉钉/企业微信
    notifier.SendToGroup("运维群", report)
    
    // 保存为 PDF
    saveToPDF(report, fmt.Sprintf("日报-%s.pdf", time.Now().Format("2006-01-02")))
})
```

### 集成点 4: 预测性维护

**传统方式：**
- 定期维护（可能过度）
- 坏了再修（可能太晚）

**AI 增强：**
```go
// AI 预测设备故障
func (a *Agent) PredictFailure(deviceID string) (*Prediction, error) {
    history := a.getDeviceHistory(deviceID, 30*24*time.Hour)
    
    prediction := a.llm.Analyze(fmt.Sprintf(`
        分析以下设备数据，预测未来 7 天内故障概率：
        设备：%s
        运行时长：%d 小时
        平均温度：%.1f℃
        告警次数：%d
        维护记录：%s
        
        请输出：
        1. 故障概率（0-100%）
        2. 可能故障类型
        3. 建议维护时间
        4. 建议维护内容
    `, deviceID, history.RunHours, history.AvgTemp, history.AlertCount, history.Maintenance))
    
    return prediction, nil
}

// 根据预测生成维护工单
if prediction.FailureProbability > 70 {
    createMaintenanceTask(MaintenanceTask{
        DeviceID:   deviceID,
        Priority:   "high",
        Scheduled:  prediction.SuggestedTime,
        Content:    prediction.SuggestedContent,
        Source:     "AI 预测",
    })
}
```

## 📊 集成检查清单

### 技术准备

- [ ] IoT 平台有 API 可对接
- [ ] 数据可以导出（MQTT/Kafka/数据库）
- [ ] 有测试环境可验证
- [ ] 有监控和日志系统

### 安全准备

- [ ] AI 操作权限已定义
- [ ] 人工确认流程已建立
- [ ] 紧急停止机制已准备
- [ ] 数据脱敏已处理

### 组织准备

- [ ] 团队了解 AI 能力边界
- [ ] 有 AI 使用规范
- [ ] 有反馈和优化机制
- [ ] 有应急预案

## 🚀 实施路线图

### 第 1 阶段：准备（1-2 周）

1. 评估现有系统接口
2. 选择 LLM 服务商
3. 搭建开发环境
4. 团队培训

### 第 2 阶段：试点（2-4 周）

1. 选择 1-2 个高价值场景
2. 开发 MVP
3. 小范围测试
4. 收集反馈

### 第 3 阶段：扩展（1-2 月）

1. 优化试点场景
2. 增加新场景
3. 完善监控和日志
4. 制定规范

### 第 4 阶段：运营（持续）

1. 持续优化 AI 表现
2. 收集用户反馈
3. 更新知识库
4. 扩展新能力

## ⚠️ 常见陷阱

### 陷阱 1: 期望过高

**错误：** "AI 能解决所有问题"

**正确：** "AI 是工具，解决特定问题"

**建议：** 从具体场景开始，逐步扩展

### 陷阱 2: 忽视数据质量

**错误：** "有数据就能用"

**正确：** "垃圾进，垃圾出"

**建议：** 先清洗和整理数据

### 陷阱 3: 跳过人工确认

**错误：** "AI 很可靠，直接自动化"

**正确：** "信任但要验证"

**建议：** 重要操作保留人工确认

### 陷阱 4: 不监控效果

**错误：** "上线就完了"

**正确：** "持续监控和优化"

**建议：** 建立效果评估指标

## 📝 核心要点

1. **从旁路分析开始** - 风险最低，快速验证价值
2. **选对场景** - 高价值、低风险、数据充足
3. **人机协作** - AI 辅助，人做决策
4. **持续优化** - 收集反馈，不断改进

## 🎓 下一步

- [02-场景案例](02-use-cases.md) - 具体应用场景详解

---

**阅读时间:** 15 分钟  
**难度:** ⭐⭐⭐☆☆
