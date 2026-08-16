# Bug reproduction

## Bug

预警事件断线续传会漏掉已解除终态，教师端一直显示处理中。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestAlertCreatedOnceWithDeclaration$ -count=1
```

## Error

目标测试失败；Bugfix 基线连续运行 20 次均失败，Gold 修复后连续 20 次通过。
