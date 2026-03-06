# 02-场景案例

> 5 个 IoT+AI 实际应用场景，附实现方案

## 场景 1: 智能告警分级

### 问题

传统告警系统：
- 阈值告警太多，运维人员麻木
- 无法区分轻重缓急
- 误报率高

### AI 解决方案

```
设备数据 → AI 分析 → 智能分级 → 差异化通知
                      ↓
         紧急→电话 | 重要→短信 | 一般→邮件
```

### 实现方案

```go
type AlertClassifier struct {
    llmClient *llm.Client
}

func (c *AlertClassifier) Classify(alert Alert) (*Classification, error) {
    prompt := fmt.Sprintf(`请分析以下设备告警，判定级别：

设备信息：%s
告警类型：%s
当前值：%.2f
阈值：%.2f
历史告警次数（24h）：%d
设备重要性：%s

级别选项：
- critical: 需要立即处理，可能影响业务
- high: 需要尽快处理，有潜在风险
- medium: 需要关注，暂不影响
- low: 可延后处理，轻微异常

请输出 JSON：
{
    "level": "级别",
    "reason": "判定原因",
    "suggested_action": "建议措施",
    "notify_method": "phone/sms/email/log"
}`,
        alert.DeviceName,
        alert.Type,
        alert.Value,
        alert.Threshold,
        alert.HistoryCount,
        alert.Importance,
    )
    
    response, err := c.llmClient.Chat([]llm.Message{
        {Role: "user", Content: prompt},
    })
    if err != nil {
        return nil, err
    }
    
    var classification Classification
    json.Unmarshal([]byte(response), &classification)
    
    return &classification, nil
}

// 使用
classifier := NewAlertClassifier(llmClient)

classification, _ := classifier.Classify(alert)

switch classification.Level {
case "critical":
    sendPhoneCall(alert)
    sendSMS(alert)
case "high":
    sendSMS(alert)
    sendEmail(alert)
case "medium":
    sendEmail(alert)
case "low":
    logAlert(alert)
}
```

### 效果

| 指标 | 改进前 | 改进后 |
|------|--------|--------|
| 日均告警数 | 500+ | 50+（分级后） |
| 误报率 | 35% | 8% |
| 响应时间 | 45 分钟 | 8 分钟 |
| 运维满意度 | 60% | 90% |

---

## 场景 2: 设备故障根因分析

### 问题

设备故障时：
- 排查靠经验，新人不会
- 同样问题重复发生
- 排查耗时长

### AI 解决方案

```
故障告警 → AI 分析 → 根因定位 → 解决方案
             ↓
      历史案例 + 知识库
```

### 实现方案

```go
type RootCauseAnalyzer struct {
    llmClient   *llm.Client
    knowledgeBase *KnowledgeBase
    caseDB      *CaseDB
}

func (a *RootCauseAnalyzer) Analyze(failure Failure) (*Analysis, error) {
    // 1. 检索相似历史案例
    similarCases := a.caseDB.SearchSimilar(failure, 5)
    
    // 2. 检索相关知识库
    knowledge := a.knowledgeBase.Search(failure.Type)
    
    // 3. AI 综合分析
    prompt := fmt.Sprintf(`设备故障分析

故障设备：%s
故障现象：%s
发生时间：%s
环境条件：%s

相似历史案例：
%s

相关知识：
%s

请分析：
1. 最可能的根因（最多 3 个，按概率排序）
2. 每个根因的概率
3. 排查步骤
4. 解决方案
5. 预防措施

输出 JSON 格式。`,
        failure.DeviceName,
        failure.Description,
        failure.Timestamp,
        failure.Environment,
        formatCases(similarCases),
        formatKnowledge(knowledge),
    )
    
    response, err := a.llmClient.Chat([]llm.Message{
        {Role: "user", Content: prompt},
    })
    if err != nil {
        return nil, err
    }
    
    var analysis Analysis
    json.Unmarshal([]byte(response), &analysis)
    
    return &analysis, nil
}

// 使用
analyzer := NewRootCauseAnalyzer(llmClient, kb, caseDB)

analysis, _ := analyzer.Analyze(failure)

fmt.Printf("根因分析结果:\n")
for i, cause := range analysis.Causes {
    fmt.Printf("%d. %s (概率：%d%%)\n", i+1, cause.Name, cause.Probability)
}
fmt.Printf("\n排查步骤:\n%s\n", analysis.Steps)
fmt.Printf("\n解决方案:\n%s\n", analysis.Solution)
```

### 效果

| 指标 | 改进前 | 改进后 |
|------|--------|--------|
| 平均排查时间 | 2 小时 | 20 分钟 |
| 一次修复率 | 65% | 85% |
| 新人上手时间 | 3 月 | 2 周 |

---

## 场景 3: 自然语言设备查询

### 问题

传统查询方式：
- 需要学习复杂查询语法
- 移动端操作不便
- 数据分散在不同系统

### AI 解决方案

```
用户自然语言 → AI 理解 → 查询数据库 → 自然语言回复
```

### 实现方案

```go
type DeviceQueryAgent struct {
    llmClient *llm.Client
    db        *gorm.DB
}

func (a *DeviceQueryAgent) Query(naturalLanguageQuery string) (string, error) {
    // 1. AI 理解意图，转换为 SQL
    prompt := fmt.Sprintf(`将自然语言查询转换为 SQL：

数据库表：
devices(id, name, location, status, temperature, power, online)
alerts(id, device_id, type, level, timestamp)

示例：
"3 号楼空调状态" → SELECT * FROM devices WHERE name LIKE '%3 号楼空调%'
"有哪些设备离线" → SELECT * FROM devices WHERE online = false
"温度最高的设备" → SELECT * FROM devices ORDER BY temperature DESC LIMIT 1

用户查询："%s"

只输出 SQL，不要其他内容。`, naturalLanguageQuery)
    
    sql, err := a.llmClient.Chat([]llm.Message{
        {Role: "user", Content: prompt},
    })
    if err != nil {
        return "", err
    }
    
    // 2. 安全校验（防止 SQL 注入）
    if !isValidSelectSQL(sql) {
        return "抱歉，无法执行此查询", nil
    }
    
    // 3. 执行查询
    rows, err := a.db.Raw(sql).Rows()
    if err != nil {
        return fmt.Sprintf("查询失败：%v", err), nil
    }
    defer rows.Close()
    
    // 4. AI 将结果转换为自然语言
    data := readRows(rows)
    
    responsePrompt := fmt.Sprintf(`查询结果：
%s

用户原始问题：%s

请用自然语言回复用户，突出关键信息。`,
        formatData(data),
        naturalLanguageQuery,
    )
    
    response, err := a.llmClient.Chat([]llm.Message{
        {Role: "user", Content: responsePrompt},
    })
    if err != nil {
        return "", err
    }
    
    return response, nil
}

// 使用
agent := NewDeviceQueryAgent(llmClient, db)

// 用户问："3 号楼空调温度多少？"
response, _ := agent.Query("3 号楼空调温度多少？")
// 回复："3 号楼空调（DEV-003）当前温度为 26.5℃，运行正常。"

// 用户问："上周有哪些设备告警？"
response, _ := agent.Query("上周有哪些设备告警？")
// 回复："上周共有 5 台设备发生告警：..."
```

### 效果

| 指标 | 改进前 | 改进后 |
|------|--------|--------|
| 查询耗时 | 5 分钟（找数据 + 查系统） | 30 秒 |
| 使用频率 | 日均 10 次 | 日均 100 次 |
| 用户满意度 | 70% | 95% |

---

## 场景 4: 能耗优化建议

### 问题

- 设备能耗高，但不知道如何优化
- 人工分析耗时，难以持续
- 缺乏系统性优化方案

### AI 解决方案

```
能耗数据 → AI 分析 → 优化建议 → 效果追踪
```

### 实现方案

```go
type EnergyOptimizer struct {
    llmClient *llm.Client
    db        *gorm.DB
}

func (o *EnergyOptimizer) AnalyzeAndSuggest(period string) (*OptimizationPlan, error) {
    // 1. 收集能耗数据
    energyData := o.getEnergyData(period)
    
    // 2. AI 分析
    prompt := fmt.Sprintf(`能耗优化分析

分析周期：%s

设备能耗数据：
%s

电价信息：
- 峰时（8:00-22:00）：1.2 元/kWh
- 谷时（22:00-8:00）：0.4 元/kWh

请分析：
1. 能耗 TOP5 设备
2. 异常能耗设备（相比历史）
3. 优化建议（具体可执行）
4. 预计节省比例
5. 投资回报周期

输出 JSON 格式。`,
        period,
        formatEnergyData(energyData),
    )
    
    response, err := o.llmClient.Chat([]llm.Message{
        {Role: "user", Content: prompt},
    })
    if err != nil {
        return nil, err
    }
    
    var plan OptimizationPlan
    json.Unmarshal([]byte(response), &plan)
    
    return &plan, nil
}

// 使用
optimizer := NewEnergyOptimizer(llmClient, db)

plan, _ := optimizer.AnalyzeAndSuggest("2026-02")

fmt.Printf("能耗优化方案:\n")
fmt.Printf("1. 高能耗设备:\n")
for _, device := range plan.TopConsumers {
    fmt.Printf("   - %s: %d kWh/月\n", device.Name, device.Consumption)
}

fmt.Printf("\n2. 优化建议:\n")
for _, suggestion := range plan.Suggestions {
    fmt.Printf("   - %s (预计节省：%d%%)\n", suggestion.Action, suggestion.SavePercent)
}

fmt.Printf("\n3. 预计月节省：%d 元\n", plan.EstimatedSave)
```

### 效果

| 指标 | 改进前 | 改进后 |
|------|--------|--------|
| 能耗分析频率 | 每季度 1 次 | 每周 1 次 |
| 优化建议数量 | 2-3 条/次 | 10+ 条/次 |
| 能耗降低 | - | 15-20% |

---

## 场景 5: 智能工单系统

### 问题

- 工单分配靠人工，效率低
- 工单描述不清晰，反复沟通
- 缺乏工单优先级判定

### AI 解决方案

```
用户报修 → AI 理解 → 自动分类 → 智能派单 → 进度跟踪
```

### 实现方案

```go
type SmartTicketSystem struct {
    llmClient *llm.Client
    db        *gorm.DB
}

func (s *SmartTicketSystem) CreateTicket(userReport UserReport) (*Ticket, error) {
    // 1. AI 理解报修内容
    prompt := fmt.Sprintf(`分析以下用户报修：

用户描述：%s
设备信息：%s
联系方式：%s

请分析：
1. 问题类型（硬件/软件/网络/其他）
2. 紧急程度（urgent/high/medium/low）
3. 可能原因
4. 建议处理人员类型（电工/网络工程师/软件工程师/通用）
5. 预计处理时长

输出 JSON 格式。`,
        userReport.Description,
        userReport.DeviceInfo,
        userReport.Contact,
    )
    
    response, err := s.llmClient.Chat([]llm.Message{
        {Role: "user", Content: prompt},
    })
    if err != nil {
        return nil, err
    }
    
    var analysis TicketAnalysis
    json.Unmarshal([]byte(response), &analysis)
    
    // 2. 创建工单
    ticket := &Ticket{
        ID:          generateTicketID(),
        Description: userReport.Description,
        Type:        analysis.IssueType,
        Priority:    analysis.Priority,
        Status:      "open",
        AssignedTo:  s.findAvailableTechnician(analysis.SuggestedRole),
        CreatedAt:   time.Now(),
        ETA:         time.Now().Add(time.Duration(analysis.EstimatedHours) * time.Hour),
    }
    
    s.db.Create(ticket)
    
    // 3. 通知处理人员
    s.notifier.Send(ticket.AssignedTo,
        fmt.Sprintf("新工单：%s\n优先级：%s\n请处理", ticket.ID, ticket.Priority),
        "high")
    
    // 4. 回复用户
    userReply := fmt.Sprintf(`您的报修已受理：
工单号：%s
问题类型：%s
优先级：%s
处理人员：%s
预计处理时间：%d 小时

如有问题请回复此消息。`,
        ticket.ID,
        ticket.Type,
        ticket.Priority,
        ticket.AssignedTo,
        analysis.EstimatedHours,
    )
    
    s.notifier.Send(userReport.Contact, userReply, "medium")
    
    return ticket, nil
}

// 使用
ticketSystem := NewSmartTicketSystem(llmClient, db)

ticket, _ := ticketSystem.CreateTicket(UserReport{
    Description: "3 号楼空调不制冷，温度一直降不下来",
    DeviceInfo:  "DEV-003",
    Contact:     "张三 138****1234",
})
```

### 效果

| 指标 | 改进前 | 改进后 |
|------|--------|--------|
| 工单创建时间 | 10 分钟 | 1 分钟 |
| 派单准确 rate | 70% | 90% |
| 用户满意度 | 75% | 92% |
| 平均处理时长 | 4 小时 | 2.5 小时 |

---

## 📊 场景选择建议

### 优先级评估矩阵

```
                    高价值
                      │
         场景 4        │        场景 1
    能耗优化           │     智能告警
                      │
    ──────────────────┼──────────────────
                      │
         场景 2        │        场景 3
    根因分析           │     自然语言查询
                      │
                    低价值
    
    低难度 ←──────────┴──────────→ 高难度
```

### 推荐实施顺序

1. **智能告警分级** - 高价值、中难度、快速见效
2. **自然语言查询** - 中价值、低难度、用户体验好
3. **根因分析** - 高价值、中难度、知识积累
4. **能耗优化** - 高价值、高难度、长期收益
5. **智能工单** - 中价值、中难度、流程优化

## 📝 核心要点

1. **选对场景** - 高价值、数据充足、团队有能力
2. **小步快跑** - 先 MVP，再迭代优化
3. **量化效果** - 设定明确指标，持续追踪
4. **用户反馈** - 收集一线反馈，不断改进

---

**阅读时间:** 30 分钟  
**难度:** ⭐⭐⭐☆☆  
**实践建议:** 选 1 个场景，2 周内做出 MVP
