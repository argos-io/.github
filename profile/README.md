<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/argos-io/.github/main/profile/assets/org-banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/argos-io/.github/main/profile/assets/org-banner-light.svg" />
  <img alt="argos-io — Open-Source Go Infrastructure for Multi-Protocol Services & AI Agents" src="https://raw.githubusercontent.com/argos-io/.github/main/profile/assets/org-banner-light.svg" width="100%" />
</picture>

**构建面向现代微服务与 AI Agent 的零依赖内核、原生协议 Go 基础设施。**

*Zero-dependency Go stdlib cores, native protocol assembly, and dual Human + AI Agent developer experience.*

</div>

---

## 核心项目（Featured Projects）

| 项目 | 定位 | 状态与协议 | 快速入口 |
| :--- | :--- | :--- | :--- |
| **[argos-io/argos](https://github.com/argos-io/argos)** | 通用插件化消息与协议开发框架：一份契约同时交付 Connect RPC、原生 gRPC / gRPC-Web、HTTP/REST + SSE、MCP、TCP Binary 与 CloudEvents | [![CI](https://github.com/argos-io/argos/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/argos-io/argos/actions/workflows/ci.yml) ![Go 1.27+](https://img.shields.io/badge/Go-1.27%2B-00ADD8?logo=go&logoColor=white) [![MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/argos-io/argos/blob/master/LICENSE) | [快速上手](https://github.com/argos-io/argos#5-分钟快速上手) · [文档中心](https://github.com/argos-io/argos/blob/master/docs/README.md) · [示例](https://github.com/argos-io/argos/tree/master/examples) · [架构](https://github.com/argos-io/argos/blob/master/docs/architecture.md) |

---

## 工程信条（Engineering Principles）

- **零依赖标准库内核（Stdlib Zero-Dep Core）**：核心抽象、内置插件与测试工具包 100% 仅依赖 Go 标准库，重依赖按嵌套子 `go.mod` 严格隔离。
- **原生协议组装（Native Protocol Assembly）**：拒绝重型 RPC 框架黑盒包装，直接基于标准库 `net/http` 与协议原语原生实现 gRPC、gRPC-Web、Connect 与 MCP，并通过官方对端四向黑盒互通测试。
- **人与 AI Agent 双一等公民（Dual Human & Agent DX）**：单一 Canonical IR 同时派生零反射 Go 代码与 MCP Tool Schema；结构化错误携带 `Retryable` 与 `Remediation` 自愈提示；CLI 全命令支持 `--json`。
- **零全局单例与确定性测试（Zero Singletons & Determinism）**：零配置文件、零隐式环境变量、零运行时全局可变状态，基于 Go 1.27 `testing/synctest` 实现毫秒级确定性并发验证。

---

## 参与社区（Community）

- **提交问题与建议**：[argos-io/argos Issues](https://github.com/argos-io/argos/issues)
- **贡献指南**：[CONTRIBUTING.md](https://github.com/argos-io/.github/blob/main/CONTRIBUTING.md)
- **安全漏洞上报**：[SECURITY.md](https://github.com/argos-io/.github/blob/main/SECURITY.md)
- **行为准则**：[CODE_OF_CONDUCT.md](https://github.com/argos-io/.github/blob/main/CODE_OF_CONDUCT.md)
