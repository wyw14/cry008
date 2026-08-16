# Bug reproduction

## Bug

同一幼儿当天申报并发更新会生成多份当前版本并返回不同 ID。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestDailyDeclarationKeepsVersions$ -count=1
```

## Error

目标测试失败；Bugfix 基线连续运行 20 次均失败，Gold 修复后连续 20 次通过。
