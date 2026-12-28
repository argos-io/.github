# 贡献指南（Contributing to argos-io）

感谢你关注并参与 **argos-io** 开源项目！无论是提交 Bug 报告、完善文档、新增协议插件，还是借助 AI Coding Agent 协同开发，请遵循以下规范以保持仓库高质量与架构一致性。

---

## 开发环境

- **Go 工具链**：**Go 1.27+**（仓库 `go.work` 已声明 `toolchain go1.27.5`）。
- **克隆与测试**：直接克隆目标仓库（如 `argos-io/argos`），无需任何环境变量或外部配置文件即可运行全部单测与基准。

## 核心架构红线

在提交任何代码变更前，请务必确认不违背以下硬性约束（详见 [AGENTS.md](https://github.com/argos-io/argos/blob/master/AGENTS.md)）：

1. **零运行时全局单例**：运行时状态必须归属显式 `*app.App` 容器；包级仅允许注册无状态 `plugin.Descriptor`。
2. **严格依赖边界**：
   - `core/`、`plugin/` 根模块（`plugin/go.mod`）与 `testing/argostest/` 必须保持 **0 个第三方依赖**（100% Go 标准库）。
   - 重依赖扩展必须置于独立嵌套子 `go.mod` 下（如 `plugin/codec/proto`、`plugin/transport/{ws,nats,kafka}`、`plugin/config/yaml`、`plugin/security/jwt`、`plugin/telemetry/otel`）。
3. **原生协议组装**：除 `test/interop/` 外，全仓任何模块严禁直接或间接引入 `google.golang.org/grpc` 或 `connectrpc.com/connect`。
4. **内核无环依赖**：`core/` 内部严格遵循 Level 0 → Level 5 单向 DAG，严禁反向导入。
5. **零隐式环境变量**：核心与插件不得隐式读取进程环境变量，配置必须通过 Go Options、`--set` 或可选 YAML 显式传入。
6. **确定性并发测试**：涉及超时、重试、熔断、心跳、停机排空的测试必须使用 `testing/synctest`，所有单元测试支持 `t.Parallel()`。

## 提交前必跑检查

在仓库根目录执行以下命令并确保全部通过：

```bash
# 1. 架构、依赖、无框架包装与 DDD 边界门禁
go run ./cmd/argos doctor --json

# 2. 全工作区 17 模块静态检查与竞态测试
go vet \
  ./cmd/argos/... ./core/... ./examples/... \
  ./plugin/... ./plugin/codec/proto/... ./plugin/config/yaml/... \
  ./plugin/naming/etcd/... ./plugin/naming/k8s/... ./plugin/security/jwt/... \
  ./plugin/telemetry/otel/... ./plugin/transport/kafka/... ./plugin/transport/nats/... ./plugin/transport/ws/... \
  ./schema/... ./test/bench/... ./test/interop/... ./testing/argostest/...

go test -race -timeout=180s -count=1 \
  ./cmd/argos/... ./core/... ./examples/... \
  ./plugin/... ./plugin/codec/proto/... ./plugin/config/yaml/... \
  ./plugin/naming/etcd/... ./plugin/naming/k8s/... ./plugin/security/jwt/... \
  ./plugin/telemetry/otel/... ./plugin/transport/kafka/... ./plugin/transport/nats/... ./plugin/transport/ws/... \
  ./schema/... ./test/bench/... ./test/interop/... ./testing/argostest/...

# 3. 独立模块隔离测试（GOWORK=off）
for d in \
  cmd/argos core examples plugin \
  plugin/codec/proto plugin/config/yaml plugin/naming/etcd plugin/naming/k8s \
  plugin/security/jwt plugin/telemetry/otel \
  plugin/transport/kafka plugin/transport/nats plugin/transport/ws \
  schema test/bench test/interop testing/argostest; do
  GOWORK=off go test -C "$d" -race -count=1 ./... || exit 1
done
```

凡新增或修改 `Transport`、`Framer`、`EnvelopeCodec`、`Serializer`、`Compressor`，须接入 `testing/argostest` 一致性测试套件并通过全部断言。

## Commit 与 PR 规范

- 使用 **Conventional Commits**（如 `feat(plugin/codec/mcp): ...`、`fix(testing/argostest): ...`、`docs: ...`）。
- 改动公开接口、协议装配边界或配置优先级时，请同步更新 `docs/` 与 `docs/adr/`。
- PR 描述请清晰说明背景、变更点、验证结果与是否涉及破坏性变更。

## 开源许可

向 `argos-io` 仓库提交贡献即表示你同意在目标仓库的开源协议（如 [MIT License](https://github.com/argos-io/argos/blob/master/LICENSE)）下授权你的贡献内容。
