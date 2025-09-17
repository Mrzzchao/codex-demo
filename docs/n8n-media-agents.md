# 基于 n8n 的多模态生成 Agent 编排方案

## 1. 目标

构建一个利用 n8n 作为低代码工作流编排器的视频与图片生成系统。系统需要：

- 接收文本指令，判别是图片还是视频生成请求。
- 在不同模型服务之间调度（例如 Stable Diffusion、Runway、Pika、OpenAI Sora 等）。
- 支持自动化的提示词扩写、参数化控制、生成结果的质量评估与回传。
- 可扩展地引入更多生成或后处理 Agent。

## 2. 总体架构

```
┌─────────────────────────┐
│ 入口（Webhook / 表单）  │
└─────────────┬───────────┘
              │
              ▼
┌─────────────────────────┐
│ 意图识别与路由 Agent    │◄──────────────┐
└─────────────┬───────────┘               │
              │                           │
      ┌───────▼─────────┐        ┌────────▼────────┐
      │ 图片生成子流程  │        │ 视频生成子流程 │
      └───────┬─────────┘        └────────┬────────┘
              │                           │
      ┌───────▼─────────┐        ┌────────▼────────┐
      │ 结果评估 / QA   │        │ 结果评估 / QA  │
      └───────┬─────────┘        └────────┬────────┘
              │                           │
              ▼                           ▼
      ┌─────────────────────────┐ ┌────────────────────────┐
      │ 统一资源管理与回传     │ │ 通知（Webhook/Email） │
      └─────────────────────────┘ └────────────────────────┘
```

关键元素：

- **入口节点**：n8n Webhook、Slack 触发器或 Google Form Trigger。
- **意图识别 Agent**：利用 OpenAI GPT、阿里灵积 Qwen 或本地 LLM 进行分类，决定进入图片或视频流程，支持多语言。
- **生成子流程**：封装至 n8n 子工作流（Subworkflow），每个 Agent 为独立 Function/HTTP Request 组合。
- **结果评估**：基于 CLIPScore、Aesthetic Score API 或自定义打分脚本。
- **资源管理**：上传到对象存储（S3/OSS），记录到数据库（Supabase、Notion、Airtable）。

## 3. 模块设计

### 3.1 入口模块

- **Webhook Trigger**：`/api/v1/media-agent`，接收 JSON `{"type": "auto", "prompt": "...", "modality": "image|video|auto", "params": {...}}`。
- **认证**：使用 n8n 内置 API Key 或自定义 HTTP Header 校验。
- **上下文加载**：可选择从知识库（例如 Pinecone、Weaviate）检索产品描述补充提示词。

### 3.2 意图识别 Agent

1. **Prompt Engineering**：
   - 通过 Function 节点构建系统提示，示例：
     ```json
     {
       "role": "system",
       "content": "你是多模态生成助手，请判断用户请求需要生成图片、视频，或两者。"
     }
     ```
2. **LLM 调用**：
   - 使用 OpenAI Chat、Anthropic、阿里通义等 n8n 节点。
   - 返回结构化 JSON，例如：
     ```json
     {
       "modality": "image",
       "style": "sci-fi cinematic",
       "prompt": "...扩写后的提示词...",
       "negative_prompt": "...",
       "duration": 10,
       "frame_rate": 24
     }
     ```
3. **Switch 节点**：根据 `modality` 分支，触发图片或视频子工作流。

### 3.3 图片生成子流程

- **Prompt 扩写 Agent**：可再次调用 LLM 进行修饰。
- **参数控制**：使用 Set 节点定义分辨率、CFG、步数。
- **生成模型调用**：
  - **Stable Diffusion API**：HTTP Request 节点，POST 至 Automatic1111 / Stable Diffusion XL 服务。
  - **Midjourney Relay**：若接入 Midjourney，可通过 n8n Discord 节点或自建 Relay。
- **后处理 Agent**：
  - 放大（Real-ESRGAN/Topaz）
  - 修复（GFPGAN、CodeFormer）
- **质量评估**：Function 节点 + 外部 API，对生成结果打分，不满足阈值时自动重试或切换模型。

### 3.4 视频生成子流程

- **脚本生成**：LLM 生成分镜或提示；使用 n8n Split in Batches 节点按镜头生成。
- **参考图生成（可选）**：调用图片子流程，为每个镜头生成关键帧。
- **视频模型调用**：
  - **Runway Gen-2 / Pika Labs / Luma Dream**：HTTP Request 节点调用其 REST API。
  - 参数包括 `prompt`, `aspect_ratio`, `duration`, `seed` 等。
- **音频 Agent**：调用 ElevenLabs、Azure TTS 生成旁白或背景音乐。
- **合成 Agent**：
  - 使用自建服务（例如基于 FFmpeg 的微服务）合并视频与音频。
  - n8n 通过 Webhook 或 Queue（RabbitMQ/Redis）调用。
- **质量控制**：视频帧抽取后调用 CLIPScore 或自训练模型检测异常帧。

### 3.5 统一资源管理

- **存储**：S3/OSS 上传节点，返回公开 URL。
- **数据库记录**：使用 Notion、Airtable、Supabase 节点记录任务、参数、得分。
- **回调通知**：Webhook Reply、Email、Slack/飞书消息。

## 4. 工作流实现示例

### 4.1 主工作流 (JSON)

```json
{
  "name": "Media Agent Orchestrator",
  "nodes": [
    {"parameters": {"httpMethod": "POST", "path": "media-agent"}, "id": "1", "name": "Webhook", "type": "n8n-nodes-base.webhook", "typeVersion": 1},
    {"parameters": {"functionCode": "return [{ json: { systemPrompt: '你是多模态助手...' } }];"}, "id": "2", "name": "Build Prompt", "type": "n8n-nodes-base.function", "typeVersion": 1},
    {"parameters": {"resource": "chat", "operation": "chat", "model": "gpt-4o-mini", "messages": "={{ [{role: 'system', content: $json.systemPrompt}, {role: 'user', content: $json.prompt}] }}"}, "id": "3", "name": "Intent LLM", "type": "n8n-nodes-base.openAi", "typeVersion": 2},
    {"parameters": {"propertyName": "modality"}, "id": "4", "name": "Switch Modality", "type": "n8n-nodes-base.switch", "typeVersion": 1},
    {"parameters": {"workflow": {"id": "image-subflow"}}, "id": "5", "name": "Call Image Workflow", "type": "n8n-nodes-base.workflow", "typeVersion": 1},
    {"parameters": {"workflow": {"id": "video-subflow"}}, "id": "6", "name": "Call Video Workflow", "type": "n8n-nodes-base.workflow", "typeVersion": 1},
    {"parameters": {"fromEmail": "ai@company.com", "toEmail": "={{$json.userEmail}}", "subject": "生成结果", "text": "生成完成: {{$json.assetUrl}}"}, "id": "7", "name": "Send Email", "type": "n8n-nodes-base.emailSend", "typeVersion": 1}
  ],
  "connections": {
    "Build Prompt": {"main": [[{"node": "Intent LLM", "type": "main", "index": 0}]]},
    "Intent LLM": {"main": [[{"node": "Switch Modality", "type": "main", "index": 0}]]},
    "Switch Modality": {
      "main": [
        [{"node": "Call Image Workflow", "type": "main", "index": 0}],
        [{"node": "Call Video Workflow", "type": "main", "index": 0}]
      ]
    }
  }
}
```

### 4.2 图片子工作流关键节点

1. **Prompt 扩写 (OpenAI 节点)**
2. **HTTP Request** 调用 Stable Diffusion：
   - URL: `https://sdxlexample/api/generate`
   - Body：`{"prompt": "{{$json.prompt}}", "negative_prompt": "{{$json.negative_prompt}}", "width": 1024, "height": 1024}`
3. **Function 节点** 处理响应，提取 Base64 图像。
4. **S3 上传节点** 上传并返回 URL。
5. **Set 节点** 输出 `{ "assetUrl": "..." }`。

### 4.3 视频子工作流关键节点

1. **脚本/提示生成 (OpenAI)**：根据主题输出镜头列表。
2. **Split In Batches**：逐条处理镜头。
3. **HTTP Request** 调 Runway API：
   - POST `https://api.runwayml.com/v1/videos`
   - Header `Authorization: Bearer {{$env.RUNWAY_API_KEY}}`
   - Body 包含 `prompt`, `duration`, `ratio` 等。
4. **Wait 节点** 轮询任务状态直至完成。
5. **音频生成 (HTTP Request)**：调用 TTS 服务。
6. **Webhook** 调用自建合成服务或直接用 Runway 内建音视频合成。
7. **上传与通知**：与图片流程相同。

## 5. Agent 扩展建议

- **控制多模型策略**：通过 Function 节点读取历史成功率，使用 Weighted Round Robin 分配模型。
- **安全与审查**：接入内容审核 API（腾讯云/阿里云），不合规时返回错误或转人工审核。
- **可视化看板**：使用 n8n 数据推送至 Grafana/Metabase，实现任务监控与告警。
- **插件化**：将常用操作封装为自定义 n8n 节点（TypeScript 编写），例如 `StableDiffusionNode`, `RunwayNode`。

## 6. 部署与运维

1. **部署 n8n**：Docker Compose（PostgreSQL + Redis），配置环境变量 `N8N_HOST`, `N8N_PORT`, `EXECUTIONS_PROCESS=main`。
2. **凭证管理**：使用 n8n Credentials 存储 API Key，避免硬编码。
3. **日志与监控**：开启 n8n 日志，使用 Prometheus Exporter 监控执行情况。
4. **任务排队**：若生成时间长，可使用 n8n Queue Mode（Redis）防止主线程阻塞。
5. **成本控制**：
   - 统计模型调用次数。
   - 使用缓存（例如保存相同提示词的结果）。
   - 支持自动降级到开源模型。

## 7. 测试场景

- **功能测试**：
  - 提交图片请求，验证生成 URL 返回。
  - 提交视频请求，验证长流程成功并生成视频链接。
- **异常测试**：
  - 模型 API 超时 -> 流程应重试或失败回调。
  - 提示词违规 -> 转内容审核节点。
- **性能测试**：批量并发 10~20 个请求，评估执行队列与外部服务的吞吐量。

## 8. 后续迭代方向

- 引入时间线编辑器，对视频镜头进行更精细的拼接。
- 支持素材库检索（例如与 DAM 系统对接）。
- 集成用户反馈循环，自动优化提示词和模型选择。
- 通过 LangChain/LangGraph 将复杂 Agent 逻辑封装为可复用组件，再由 n8n 调用。

