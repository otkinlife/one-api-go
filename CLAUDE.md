# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

这是一个 Go 语言编写的 OpenAI API 客户端库 (one-api-go)，支持 OpenAI 兼容的 API 服务（如 NewAPI）。模块路径：`github.com/otkinlife/one-api-go`

## 常用命令

```bash
# 运行所有测试
go test -v ./ai/...

# 运行单个测试
go test -v ./ai/ -run TestBasicConversation

# 运行性能测试
go test -bench=. ./ai/...

# 构建验证
go build ./...
```

## 代码架构

所有核心代码位于 `ai/` 包中，采用 Builder 模式构建请求：

### 核心组件

- **Client** (`client.go`): API 客户端入口，提供 `ChatCompletion`、`ChatCompletionStream` 和 `ListModels` 方法
- **Config** (`config.go`, `config_loader.go`): 配置管理，支持链式设置（WithTimeout/WithHeaders/WithProxy）和从文件/环境变量加载
- **RequestBuilder** (`request.go`): 链式构建 ChatRequest
- **MessageBuilder** (`message.go`): 链式构建消息数组，支持多模态（文本+图片）
- **ToolBuilder** (`utils.go`): 链式构建 Function Calling 工具定义
- **StreamReader** (`stream.go`): SSE 流式响应处理
- **Types** (`types.go`): 请求/响应数据结构定义（ChatRequest, ChatResponse, Model, ModelsResponse 等）

### 数据流

```
Config → Client → RequestBuilder.Build() → ChatRequest → HTTP POST → ChatResponse/StreamReader
```

### 使用示例

```go
// 创建客户端
config := ai.NewConfig("https://api.example.com", "your-key")
client := ai.NewClient(config)

// 构建消息
messages := ai.NewMessageBuilder().
    System("你是助手").
    User("你好").
    Build()

// 构建请求并发送
req := ai.NewRequest("gpt-4").
    Messages(messages).
    Temperature(0.7).
    Build()

resp, err := client.ChatCompletion(ctx, req)
```

## 测试配置

测试需要 `config.json` 文件或环境变量 `OPENAI_API_KEY` / `OPENAI_BASE_URL`。配置文件格式见 `README.md`。
