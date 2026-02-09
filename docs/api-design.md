# Core-S3-Assistant API 接口设计

## 文档信息
| 项目 | 内容 |
|------|------|
| 项目名称 | Core-S3-Assistant |
| 文档版本 | v0.1 |

---

## 1. 设备端 Web API（配置页）

设备启动 HTTP Server，提供以下 RESTful 接口供配置页调用。

### 1.1 基础信息

| 项目 | 值 |
|------|-----|
| 基础 URL | `http://192.168.4.1`（AP 模式）或 `http://<device-ip>`（STA 模式） |
| 协议 | HTTP 1.1 |
| 数据格式 | JSON |
| 字符编码 | UTF-8 |

### 1.2 系统信息
```
GET /api/system/info
```
**响应**：
```json
{
  "device": "CoreS3",
  "firmware_version": "1.0.0",
  "mac": "AA:BB:CC:DD:EE:FF",
  "uptime_seconds": 3600,
  "free_heap": 180000,
  "wifi_connected": true,
  "wifi_rssi": -45
}
```

### 1.3 配置管理
```
GET    /api/config                  # 获取所有配置（API Key 返回掩码）
PUT    /api/config                  # 批量更新配置
GET    /api/config/:key             # 获取单个配置项
PUT    /api/config/:key             # 更新单个配置项
POST   /api/config/reset            # 恢复出厂设置
```

**GET /api/config 响应示例**：
```json
{
  "wifi_ssid": "MyNetwork",
  "wifi_password": "********",
  "asr_provider": "xunfei",
  "asr_api_key": "****abcd",
  "tts_provider": "xunfei",
  "tts_api_key": "****efgh",
  "llm_provider": "openai",
  "llm_api_key": "****ijkl",
  "llm_model": "gpt-4o-mini",
  "llm_base_url": "",
  "wake_word": "小助手",
  "wake_mode": "button",
  "focus_duration": 25,
  "focus_break": 5,
  "camera_enabled": false,
  "distraction_sensitivity": "medium",
  "sleep_bedtime": "23:00",
  "sleep_deadline": "00:00",
  "sleep_interval": 15,
  "sync_service": "none",
  "language": "zh-CN",
  "brightness": 80,
  "volume": 70
}
```

**PUT /api/config 请求示例**：
```json
{
  "wifi_ssid": "NewNetwork",
  "wifi_password": "newpassword",
  "llm_provider": "openai",
  "llm_api_key": "sk-xxxxxxxxxxxxx"
}
```

### 1.4 Wi-Fi 管理
```
GET    /api/wifi/scan               # 扫描可用 Wi-Fi 列表
POST   /api/wifi/connect            # 连接指定 Wi-Fi
GET    /api/wifi/status             # 获取 Wi-Fi 连接状态
```

**GET /api/wifi/scan 响应**：
```json
{
  "networks": [
    {"ssid": "MyNetwork", "rssi": -45, "auth": "WPA2"},
    {"ssid": "Office-5G", "rssi": -60, "auth": "WPA2"},
    {"ssid": "Guest", "rssi": -75, "auth": "OPEN"}
  ]
}
```

### 1.5 任务管理
```
GET    /api/tasks                   # 获取任务列表（支持分页和筛选）
POST   /api/tasks                   # 创建任务
GET    /api/tasks/:id               # 获取单个任务详情
PUT    /api/tasks/:id               # 更新任务
DELETE /api/tasks/:id               # 删除任务
POST   /api/tasks/:id/complete      # 标记任务完成
POST   /api/tasks/:id/undo          # 撤销上一步操作
```

**GET /api/tasks 查询参数**：
| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| status | string | all | pending / in_progress / completed / all |
| priority | string | all | urgent / high / medium / low / all |
| page | int | 1 | 页码 |
| limit | int | 20 | 每页数量 |
| sort | string | created_at | 排序字段 |
| order | string | desc | asc / desc |

**POST /api/tasks 请求示例**：
```json
{
  "title": "写周报",
  "description": "本周工作总结",
  "priority": "high",
  "due": "2025-01-20T18:00:00",
  "tags": ["工作"],
  "subtasks": [
    {"title": "收集本周数据", "estimated_minutes": 15},
    {"title": "撰写总结", "estimated_minutes": 30}
  ]
}
```

### 1.6 专注模式
```
POST   /api/focus/start             # 开始专注
POST   /api/focus/stop              # 结束专注
GET    /api/focus/status            # 获取当前专注状态
GET    /api/focus/history           # 获取专注历史记录
```

**POST /api/focus/start 请求**：
```json
{
  "task_id": "uuid-xxx",
  "duration_minutes": 25
}
```

**GET /api/focus/status 响应**：
```json
{
  "active": true,
  "session_id": "uuid-xxx",
  "task_id": "uuid-yyy",
  "task_title": "写周报",
  "duration_minutes": 25,
  "elapsed_minutes": 12,
  "remaining_minutes": 13,
  "distractions_count": 1,
  "started_at": "2025-01-20T14:00:00"
}
```

### 1.7 统计数据
```
GET    /api/stats/focus             # 专注统计
GET    /api/stats/sleep             # 睡眠提醒统计
GET    /api/stats/tasks             # 任务完成统计
```

**GET /api/stats/focus 查询参数**：
| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| period | string | week | day / week / month |
| start_date | string | — | 起始日期 YYYY-MM-DD |
| end_date | string | — | 结束日期 YYYY-MM-DD |

**响应示例**：
```json
{
  "period": "week",
  "total_sessions": 15,
  "total_minutes": 375,
  "avg_minutes_per_day": 53.6,
  "completion_rate": 0.87,
  "distraction_count": 8,
  "daily": [
    {"date": "2025-01-14", "sessions": 3, "minutes": 75},
    {"date": "2025-01-15", "sessions": 2, "minutes": 50}
  ]
}
```

---

## 2. 云端 API 对接规范

### 2.1 ASR API 调用约定

**通用参数**：
| 参数 | 值 |
|------|-----|
| 音频格式 | PCM 16kHz 16bit 单声道 |
| 编码 | raw / opus |
| 传输方式 | WebSocket（流式）/ HTTP POST（非流式） |
| 超时 | 10 秒 |

**讯飞 ASR 适配层接口**：
```c
typedef struct {
    const char *app_id;
    const char *api_key;
    const char *api_secret;
    const char *language;      // "zh_cn" | "en_us"
} asr_config_t;

typedef void (*asr_callback_t)(const char *text, bool is_final);

esp_err_t asr_init(const asr_config_t *config);
esp_err_t asr_start(asr_callback_t callback);
esp_err_t asr_feed(const uint8_t *audio, size_t len);
esp_err_t asr_stop(void);
void      asr_destroy(void);
```

### 2.2 LLM API 调用约定

**OpenAI 兼容格式**：
```
POST {base_url}/v1/chat/completions
Content-Type: application/json
Authorization: Bearer {api_key}
```

**请求体**：
```json
{
  "model": "gpt-4o-mini",
  "messages": [
    {"role": "system", "content": "你是 CoreS3 智能助手..."},
    {"role": "user", "content": "帮我添加一个任务：明天下午交报告"}
  ],
  "temperature": 0.3,
  "max_tokens": 500,
  "stream": true,
  "response_format": {"type": "json_object"}
}
```

**Streaming 响应解析**：
```
data: {"choices":[{"delta":{"content":"{\"intent\":"}}]}
data: {"choices":[{"delta":{"content":"\"add_task\""}}]}
...
data: [DONE]
```

**LLM 适配层接口**：
```c
typedef struct {
    const char *provider;      // "openai" | "qwen" | "wenxin" | "kimi"
    const char *api_key;
    const char *model;
    const char *base_url;
    float temperature;
    int max_tokens;
    bool stream;
} llm_config_t;

typedef void (*llm_stream_cb_t)(const char *chunk, bool is_done);

esp_err_t llm_init(const llm_config_t *config);
esp_err_t llm_chat(const char *messages_json, llm_stream_cb_t callback);
void      llm_destroy(void);
```

### 2.3 TTS API 调用约定

**通用参数**：
| 参数 | 值 |
|------|-----|
| 输出格式 | PCM 16kHz 16bit / MP3 |
| 音色 | 可配置（男声/女声） |
| 语速 | 1.0（默认） |
| 传输方式 | HTTP POST → 流式音频 |

**TTS 适配层接口**：
```c
typedef struct {
    const char *provider;
    const char *api_key;
    const char *voice;         // 音色 ID
    float speed;               // 0.5 ~ 2.0
} tts_config_t;

typedef void (*tts_audio_cb_t)(const uint8_t *audio, size_t len, bool is_done);

esp_err_t tts_init(const tts_config_t *config);
esp_err_t tts_speak(const char *text, tts_audio_cb_t callback);
void      tts_destroy(void);
```

---

## 3. 第三方同步 API 对接

### 3.1 Notion API
```
Base URL: https://api.notion.com/v1
Authorization: Bearer {notion_token}
Notion-Version: 2022-06-28
```

**任务映射**：
| 本地字段 | Notion 属性 | 类型 |
|----------|-------------|------|
| title | Name | title |
| priority | Priority | select |
| status | Status | status |
| due | Due Date | date |
| tags | Tags | multi_select |

### 3.2 飞书任务 API
```
Base URL: https://open.feishu.cn/open-apis/task/v2
Authorization: Bearer {feishu_token}
```

### 3.3 滴答清单 API
```
Base URL: https://api.dida365.com/open/v1
Authorization: Bearer {dida_token}
```

---

## 4. 错误码规范

### 4.1 设备端 API 错误码
| HTTP 状态码 | 错误码 | 说明 |
|-------------|--------|------|
| 200 | 0 | 成功 |
| 400 | 1001 | 参数错误 |
| 400 | 1002 | 配置项不存在 |
| 401 | 2001 | 未授权（需设备端确认） |
| 404 | 3001 | 任务不存在 |
| 409 | 3002 | 任务状态冲突 |
| 500 | 5001 | 存储写入失败 |
| 500 | 5002 | 内部错误 |
| 503 | 5003 | 服务不可用（正在初始化） |

**错误响应格式**：
```json
{
  "error": {
    "code": 1001,
    "message": "参数 'wifi_ssid' 不能为空"
  }
}
```

### 4.2 云端 API 错误处理策略
| 场景 | 策略 |
|------|------|
| 网络超时 | 重试 2 次，间隔 1 秒 |
| 401 Unauthorized | 提示用户检查 API Key |
| 429 Rate Limit | 指数退避重试（2s/4s/8s），最多 3 次 |
| 500 Server Error | 重试 1 次，失败后提示用户稍后再试 |
| 网络断开 | 切换离线模式（若可用） |
