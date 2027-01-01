> 未完成撰写的文档，因为版本迭代过快，跟新版本会存在一定差异，后续会进行补充完善。

## 什么是 LLM

大语言模型（LLM）是一类规模庞大的深度学习模型，通常在海量无标注数据上通过自监督学习进行预训练。这些训练数据往往包含数十亿至数万亿个 token。

通过预训练，大语言模型能够学习文本中的语言规律、语义信息以及词语、短语和上下文之间的关系。基于这些能力，大语言模型可以预测并生成自然语言，并执行回答问题、文本总结、机器翻译和内容生成等任务。

此外，大语言模型还可以使用规模较小、针对特定领域或任务的数据进行微调，从而提升其在特定任务上的表现。

## Chat completions

/v1/chat/completions 文本生成和聊天应用的接口

独立模式：会自动将 /v1/chat/completions 请求映射到 completions 路由类型，因此无需显式路由配置。

`yaml-language-server: $schema=https://dubml.dev/schema/config`

自路由
```
llm:
  models:
  - provider: openAI
    apiKey: "$OPENAI_API_KEY"
    type: "*"
```

curl http://localhost:4000/v1/chat/completions \
-H "Content-Type: application/json" \
-d '{
"model": "gpt-4o",
"messages": [{"role":"user","content":"hello"}]
}'

指定路由
```
gateways:
  default:
    port: 4000

routes:
- backends:
  - ai:
      provider:
        openAI: {}
        type: openai
  policies:
    ai:
      routes:
        "/v1/chat/completions": "completions" 
        "/v1/embeddings": "embeddings"
    backendAuth:
      key: "$OPENAI_API_KEY"
```

## Responses

/v1/responses  有状态、多步骤模型交互的接口。

文本和多模态生成、内置工具以及多轮对话状态，这些请求代理到您配置的提供商，同时提供令牌使用情况跟踪、可观测性指标和策略执行。

`yaml-language-server: $schema=https://dubml.dev/schema/config`

自路由
```
llm:
  models:
  - provider: openAI
    apiKey: "$OPENAI_API_KEY"
    type: "*"
```

指定路由

```
gateways:
  default:
    port: 4000

routes:
- backends:
  - ai:
      provider:
        openAI: {}
        type: openai
  policies:
    ai:
      routes:
        "/v1/responses": "responses"
    backendAuth:
      key: "$OPENAI_API_KEY"
```

## Messages

`/v1/messages` 原生接口

`yaml-language-server: $schema=https://dubml.dev/schema/config`

自路由
```

```

指定路由

```

```

## Embedding

/v1/embeddings 创建文本的向量表示，可用于搜索、检索、聚类和其他语义工作流程

```

```


## Realtime

以获取基于 WebSocket 的交互的令牌使用情况跟踪和可观测性。


## Passthrough


## Token count


## Provider

ChatGPT
Authropic
Gemini

## Clients
Claude code
Codex
Antigravity CLI