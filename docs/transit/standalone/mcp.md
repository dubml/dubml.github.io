> 未完成撰写的文档，因为版本迭代过快，跟新版本会存在一定差异，后续会进行补充完善。

模型上下文协议（MCP）是一种开放标准，用于规范 AI 应用连接外部数据源和工具的方式。如果没有 MCP，开发者通常需要针对应用所需访问的不同工具和数据源分别实现集成，这会增加开发和维护成本，并使扩展变得更加复杂。借助 MCP，可以通过统一的接口简化和标准化这类集成。

MCP Server 负责向 AI 应用暴露数据、工具等能力。MCP Server既可以运行在本地，也可以部署在远程环境中。对于远程 MCP Server，通常还需要配置适当的身份认证和授权机制，以确保对数据和工具的安全访问。

## MCP 和 A2A

MCP 和 Agent-to-Agent（A2A）是智能体系统中两类重要的开放协议。MCP主要用于规范 AI 应用与外部工具、资源和其他上下文能力之间的连接；A2A则主要用于实现不同智能体之间的发现、通信与协作，包括消息交换、任务管理以及长时间运行任务等场景。

MCP采用 JSON-RPC 进行协议通信。A2A则定义了统一的数据模型和操作语义，并支持 JSON-RPC、gRPC 和 HTTP+JSON/REST 等多种协议绑定。两者关注的层次不同，因此通常可以互补使用：智能体可以通过 MCP 使用工具和访问资源，同时通过 A2A 与其他智能体协作。

虽然 MCP 和 A2A已经对通信、安全和授权等机制进行了规范，但它们本身并不构成完整的企业级智能体基础设施。实际部署大规模智能体系统时，通常还需要解决跨智能体、工具、内部系统和外部模型之间的治理、可观测性、可靠性以及性能等问题。

智能体系统中的交互可能跨越不同系统、组织和数据边界，并可能具有动态、多模态和长时间运行等特点，因此会带来进一步的工程复杂性，包括：

- 安全性：如何统一管理跨智能体、工具和服务的身份认证、授权和审计？

- 治理：如何在自主工作流中实施数据驻留、访问控制和合规策略？

- 可观测性：如何跟踪智能体执行了什么操作、何时执行以及调用链路和执行结果？

- 可扩展性与性能：如何在保证低延迟的同时处理并发、重试、超时和故障恢复？

## 模式  - 自路由 mcp 和指定路由 mcp
`
`yaml-language-server: $schema=https://dubml.dev/schema/config`

```
mcp:
  targets:
  - name: jira
    mcp:
      host: https://mcp.atlassian.com/v1/mcp
  - name: linear
    mcp:
      host: https://mcp.linear.app/mcp
```

```
gateways:
  default:
    port: 3000
routes:
- name: tools
  matches:
  - path:
      pathPrefix: /mcp
  backends:
  - mcp:
      targets:
      - name: jira
        mcp:
          host: https://mcp.atlassian.com/v1/mcp
      - name: linear
        mcp:
          host: https://mcp.linear.app/mcp
```

