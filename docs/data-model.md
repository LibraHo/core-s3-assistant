# Core-S3-Assistant 数据模型

## 文档信息
| 项目 | 内容 |
|------|------|
| 项目名称 | Core-S3-Assistant |
| 文档版本 | v0.1 |

---

## 1. 存储架构

```
┌─────────────────────────────────────────────┐
│                  存储层级                      │
├──────────┬──────────┬──────────┬─────────────┤
│   NVS    │  SPIFFS  │  SD 卡   │    RAM      │
│ (64KB)   │ (2MB)    │ (可选)   │  (PSRAM)    │
├──────────┼──────────┼──────────┼─────────────┤
│ 配置项    │ 任务数据  │ 日志归档  │ 运行时缓存   │
│ Wi-Fi 凭据│ 专注记录  │ 任务备份  │ 任务索引     │
│ API Key  │ 统计数据  │ 统计导出  │ 对话上下文   │
│ 设备状态  │ Web 资源  │ 录音暂存  │ 音频缓冲    │
└──────────┴──────────┴──────────┴─────────────┘
```

---

## 2. 配置数据（NVS）

### 2.1 NVS 命名空间
| 命名空间 | 用途 |
|----------|------|
| `wifi` | Wi-Fi 凭据 |
| `api` | API Key（加密存储） |
| `voice` | 语音相关配置 |
| `focus` | 专注模式配置 |
| `sleep` | 睡眠提醒配置 |
| `sync` | 同步服务配置 |
| `system` | 系统配置 |
| `state` | 设备运行状态 |

### 2.2 配置项存储格式
```c
// NVS Key 命名规则：namespace.key，总长度 ≤ 15 字节

// wifi 命名空间
"wifi.ssid"       // string, max 32 bytes
"wifi.pass"       // string, max 64 bytes (AES encrypted)
"wifi.proxy"      // string, max 128 bytes

// api 命名空间（所有值 AES-256-CBC 加密）
"api.asr_key"     // string, encrypted
"api.tts_key"     // string, encrypted
"api.llm_key"     // string, encrypted
"api.sync_tok"    // string, encrypted

// voice 命名空间
"voice.asr"       // uint8: 0=xunfei, 1=baidu, 2=tencent, 3=aliyun, 4=whisper
"voice.tts"       // uint8: 0=xunfei, 1=baidu, 2=volcano
"voice.wake"      // string, max 16 bytes (唤醒词)
"voice.mode"      // uint8: 0=button, 1=wake_word, 2=always_on

// focus 命名空间
"focus.dur"       // uint16: 默认专注时长（分钟）
"focus.brk"       // uint16: 休息时长（分钟）
"focus.cam"       // uint8: 0=off, 1=on
"focus.sens"      // uint8: 0=low, 1=medium, 2=high

// sleep 命名空间
"sleep.bed"       // uint16: 就寝时间（分钟数，如 23:00=1380）
"sleep.ddl"       // uint16: 最晚时间
"sleep.intv"      // uint16: 提醒间隔（分钟）

// system 命名空间
"sys.lang"        // uint8: 0=zh-CN, 1=en-US
"sys.bright"      // uint8: 0-100
"sys.volume"      // uint8: 0-100
"sys.llm"         // uint8: 0=openai, 1=qwen, 2=wenxin, 3=kimi, 4=deepseek
"sys.model"       // string, max 32 bytes (模型 ID)
"sys.base_url"    // string, max 128 bytes
```

---

## 3. 任务数据（SPIFFS）

### 3.1 任务文件结构
```
/spiffs/
├── tasks/
│   ├── active.json          # 活跃任务（pending + in_progress）
│   ├── completed.json       # 已完成任务（保留最近 100 条）
│   └── archive/             # 归档（按月）
│       ├── 2025-01.json
│       └── 2025-02.json
├── focus/
│   ├── sessions.json        # 专注会话记录
│   └── stats.json           # 专注统计汇总
├── sleep/
│   └── stats.json           # 睡眠提醒统计
└── web/
    ├── index.html           # 配置页 HTML
    ├── style.css            # 样式
    └── app.js               # 前端逻辑
```

### 3.2 任务对象（Task）
```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "title": "写周报",
  "description": "本周工作总结与下周计划",
  "priority": "high",
  "status": "pending",
  "due": "2025-01-20T18:00:00+08:00",
  "tags": ["工作", "周报"],
  "subtasks": [
    {
      "id": "sub-001",
      "title": "收集本周数据",
      "status": "pending",
      "estimated_minutes": 15,
      "actual_minutes": 0
    },
    {
      "id": "sub-002",
      "title": "撰写总结",
      "status": "pending",
      "estimated_minutes": 30,
      "actual_minutes": 0
    }
  ],
  "estimated_minutes": 45,
  "actual_minutes": 0,
  "created_at": "2025-01-20T09:00:00+08:00",
  "updated_at": "2025-01-20T09:00:00+08:00",
  "completed_at": null,
  "synced": false,
  "sync_id": null
}
```

### 3.3 字段约束
| 字段 | 类型 | 约束 |
|------|------|------|
| id | string | UUID v4，36 字节 |
| title | string | 必填，1-100 字符 |
| description | string | 可选，0-500 字符 |
| priority | enum | `urgent` / `high` / `medium` / `low`，默认 `medium` |
| status | enum | `pending` / `in_progress` / `completed` / `cancelled` |
| due | string | ISO 8601 datetime，可选 |
| tags | string[] | 0-5 个标签，每个 1-20 字符 |
| subtasks | Task[] | 0-10 个子任务 |
| estimated_minutes | int | 0-480（最长 8 小时） |
| actual_minutes | int | 0-480 |
| synced | bool | 是否已同步到第三方 |
| sync_id | string | 第三方平台的任务 ID |

---

## 4. 专注会话数据

### 4.1 专注会话对象（FocusSession）
```json
{
  "session_id": "fs-20250120-001",
  "task_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "task_title": "写周报",
  "duration_minutes": 25,
  "start_time": "2025-01-20T14:00:00+08:00",
  "end_time": "2025-01-20T14:25:00+08:00",
  "status": "completed",
  "distractions": [
    {
      "type": "phone",
      "start_time": "2025-01-20T14:10:30+08:00",
      "duration_seconds": 45,
      "alert_level": "light"
    }
  ],
  "actual_focus_minutes": 24,
  "completion_rate": 0.96
}
```

### 4.2 专注统计汇总（FocusStats）
```json
{
  "date": "2025-01-20",
  "total_sessions": 3,
  "total_focus_minutes": 72,
  "total_distraction_count": 2,
  "total_distraction_seconds": 120,
  "avg_focus_rate": 0.94,
  "tasks_completed": 1
}
```

---

## 5. 睡眠提醒数据

### 5.1 睡眠提醒记录（SleepRecord）
```json
{
  "date": "2025-01-20",
  "bedtime_config": "23:00",
  "first_reminder": "2025-01-20T23:00:00+08:00",
  "reminders": [
    {"time": "2025-01-20T23:00:00+08:00", "level": "light", "response": "delay_10"},
    {"time": "2025-01-20T23:10:00+08:00", "level": "medium", "response": "delay_10"},
    {"time": "2025-01-20T23:20:00+08:00", "level": "medium", "response": "confirm"}
  ],
  "actual_sleep_time": "2025-01-20T23:20:00+08:00",
  "total_reminders": 3,
  "total_delay_minutes": 20
}
```

---

## 6. 对话上下文数据（RAM）

### 6.1 对话消息对象（ChatMessage）
```json
{
  "role": "user",
  "content": "帮我添加一个任务：明天下午写报告",
  "timestamp": "2025-01-20T14:00:00+08:00"
}
```

### 6.2 对话上下文管理
```json
{
  "max_turns": 5,
  "messages": [
    {"role": "system", "content": "你是 CoreS3 智能助手..."},
    {"role": "user", "content": "帮我添加一个任务：写周报"},
    {"role": "assistant", "content": "{\"intent\":\"add_task\",...}"},
    {"role": "user", "content": "把截止时间改成后天"},
    {"role": "assistant", "content": "{\"intent\":\"modify_task\",...}"}
  ],
  "environment": {
    "current_time": "2025-01-20T14:00:00+08:00",
    "focus_active": false,
    "pending_tasks_count": 5,
    "task_summary": "今天有3个任务待完成：写周报(高)、回复邮件(中)、整理文档(低)"
  }
}
```

---

## 7. 操作日志（Undo 支持）

### 7.1 操作记录对象（OperationLog）
```json
{
  "op_id": "op-20250120-001",
  "timestamp": "2025-01-20T14:05:00+08:00",
  "action": "create_task",
  "target_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "before": null,
  "after": {"id": "a1b2...", "title": "写周报", "...": "..."},
  "undone": false
}
```

**支持撤销的操作**：
| 操作 | 撤销行为 |
|------|----------|
| `create_task` | 删除该任务 |
| `update_task` | 恢复 before 状态 |
| `delete_task` | 恢复 before 状态的任务 |
| `complete_task` | 恢复为 pending 状态 |

- 保留最近 20 条操作记录。
- 仅支持撤销最近一步操作。

---

## 8. 数据容量估算

| 数据类型 | 单条大小 | 最大条数 | 总估算 |
|----------|----------|----------|--------|
| 活跃任务 | ~500B | 100 | ~50KB |
| 已完成任务 | ~500B | 100 | ~50KB |
| 专注会话 | ~300B | 500 | ~150KB |
| 专注统计 | ~200B | 365 | ~73KB |
| 睡眠记录 | ~300B | 365 | ~110KB |
| 操作日志 | ~500B | 20 | ~10KB |
| Web 资源 | — | — | ~500KB |
| **合计** | | | **~943KB** |

SPIFFS 分区 2MB 充足，留有约 1MB 余量。

---

## 9. 数据生命周期

| 数据 | 保留策略 | 清理时机 |
|------|----------|----------|
| 活跃任务 | 永久（直到完成/删除） | 用户操作 |
| 已完成任务 | 保留最近 100 条 | 超出时移入归档 |
| 归档任务 | SD 卡保留 / 按月清理 | 每月首日 |
| 专注会话 | 保留最近 500 条 | 超出时删除最旧 |
| 统计数据 | 保留 365 天 | 每日检查清理过期 |
| 操作日志 | 保留 20 条 | 超出时 FIFO |
| 对话上下文 | 5 轮 | 每次对话结束重置 |
