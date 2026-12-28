# 安全政策（Security Policy）

我们非常重视 **argos-io** 旗下项目（包括 [argos-io/argos](https://github.com/argos-io/argos)）的安全性。

## 支持版本

| 分支 / 版本 | 安全更新支持 |
| :--- | :--- |
| `master`（最新提交） | ✅ 支持 |

## 私密漏洞上报

**请勿在公开 GitHub Issue、Discussion 或 PR 中披露疑似安全漏洞。**

请通过 GitHub Private Vulnerability Reporting 私密提交报告：

- https://github.com/argos-io/argos/security/advisories/new

提交时请尽量附带：

1. 受影响的仓库、模块与提交 SHA / 版本；
2. 漏洞类型与潜在影响（例如 DoS / 内存耗尽、鉴权绕过、Origin/CSRF 校验、PII 泄漏、头注入等）；
3. 可复现的最小步骤或 PoC（如单测用例）；
4. 如有，建议的修复方案。

## 响应时间目标

- **确认收到**：3 个工作日内
- **初步评估与定级**：7 个工作日内
- **修复与公告**：确认后将尽快在修复就绪时发布补丁提交与安全通告，并在征得同意后致谢报告者。

## 安全范围说明

我们重点关注以下边界问题：

- 帧解析、解压或 HTTP/WS 请求体读取绕过 `MaxRecvMsgSize` / `MaxSendMsgSize` / `MaxDecompressedSize` 导致资源耗尽；
- 鉴权 / RBAC / mTLS / JWT(JWKS) / API Key 校验绕过或常量时间比较缺失；
- MCP Streamable HTTP / HTTPJSON 路由隔离、Origin 校验或头注入问题；
- 日志、Trace、Admin 自省接口或录制回放文件中的敏感信息 / PII 泄漏；
- 运行时模块意外引入禁止的外部重依赖或隐式读取环境变量。
