## Summary
<!-- 简述本次变更的背景、目标与核心改动 -->

## Related Issues / ADRs
<!-- 关联 Issue 或 ADR，例如 Fixes #123 / Ref ADR-0014 -->

## Type of Change
- [ ] `feat`: 新功能或新插件
- [ ] `fix`: Bug 修复
- [ ] `perf`: 性能优化
- [ ] `refactor`: 代码重构（无行为变化）
- [ ] `docs`: 文档 / 注释 / 示例更新
- [ ] `test`: 测试补充或修复
- [ ] `ci` / `chore`: CI 或工程配置维护

## Argos Gate Checklist
- [ ] `go run ./cmd/argos doctor --json` 通过（依赖边界、无环 DAG、零框架包装、零隐式环境变量、零运行时全局单例）
- [ ] 受影响模块及全仓 `go vet ./...` 与 `go test -race -count=1 ./...` 通过
- [ ] 涉及独立模块变更时已通过 `GOWORK=off go test -C <module> -race -count=1 ./...`
- [ ] 如新增/修改 `Transport`、`Framer`、`EnvelopeCodec`、`Serializer` 或 `Compressor`，已接入 `testing/argostest` 一致性测试套件
- [ ] 如涉及超时/重试/熔断/心跳/停机排空测试，已使用 `testing/synctest`
- [ ] 如改动公开接口、协议装配边界或配置优先级，已同步更新 `docs/` 与 `docs/adr/`
