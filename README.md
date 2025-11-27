# one-api-go

Go 语言 OpenAI API 客户端库，支持 NewAPI 等 OpenAI 兼容服务。

## 安装

```bash
go get github.com/otkinlife/one-api-go
```

## 快速开始

```go
package main

import (
    "context"
    "fmt"
    "github.com/otkinlife/one-api-go/ai"
)

func main() {
    // 创建客户端
    config := ai.NewConfig("https://your-newapi-server", "your-api-key")
    client := ai.NewClient(config)
    ctx := context.Background()

    // 构建消息
    messages := ai.NewMessageBuilder().
        System("你是一个助手").
        User("你好").
        Build()

    // 发送请求
    req := ai.NewRequest("gpt-4").
        Messages(messages).
        Temperature(0.7).
        Build()

    resp, err := client.ChatCompletion(ctx, req)
    if err != nil {
        panic(err)
    }

    fmt.Println(ai.ExtractContent(resp.Choices[0].Message))
}
```

## 功能特性

### 聊天补全

```go
// 普通请求
resp, err := client.ChatCompletion(ctx, req)

// 流式请求
stream, err := client.ChatCompletionStream(ctx, req)
defer stream.Close()
for {
    resp, err := stream.Recv()
    if err == io.EOF {
        break
    }
    // 处理响应...
}
```

### 获取模型列表

```go
resp, err := client.ListModels(ctx)
if err != nil {
    panic(err)
}
for _, model := range resp.Data {
    fmt.Printf("模型: %s (owned_by: %s)\n", model.ID, model.OwnedBy)
}
```

### 多模态消息（图片）

```go
messages := ai.NewMessageBuilder().
    UserWithImages("描述这张图片", "https://example.com/image.jpg").
    Build()
```

### Function Calling

```go
tools := ai.NewToolBuilder().
    AddWeatherFunction().
    AddSearchFunction().
    Build()

req := ai.NewRequest("gpt-4").
    Messages(messages).
    Tools(tools...).
    ToolChoice("auto").
    Build()
```

### 自定义参数

```go
req := ai.NewRequest("gpt-4").
    Messages(messages).
    Temperature(0.7).
    MaxTokens(1000).
    Extra("presence_penalty", 0.1).
    Extra("response_format", map[string]string{"type": "json_object"}).
    Build()
```

## 配置方式

### 代码配置

```go
config := ai.NewConfig("https://api.example.com", "your-key").
    WithTimeout(60 * time.Second).
    WithHeaders(map[string]string{"X-Custom": "value"}).
    WithRetry(3)
```

### 环境变量

```bash
export OPENAI_BASE_URL=https://your-newapi-server
export OPENAI_API_KEY=your-api-key
```

```go
config := ai.LoadConfigFromEnv()
```

### 配置文件

创建 `config.json`：

```json
{
  "openai": {
    "base_url": "https://your-newapi-server",
    "api_key": "your-api-key",
    "timeout": "60s",
    "retry_count": 3,
    "headers": {
      "User-Agent": "OpenAI-Go-Client/1.0"
    }
  },
  "models": {
    "chat": "gpt-4",
    "vision": "gpt-4-vision",
    "function": "gpt-4"
  },
  "defaults": {
    "temperature": 0.7,
    "max_tokens": 1000,
    "top_p": 0.9
  }
}
```

```go
config, configFile, err := ai.LoadConfigFromFile("config.json")
```

## 运行测试

```bash
# 运行所有测试
go test -v ./ai/...

# 运行单个测试
go test -v ./ai/ -run TestListModels
```
