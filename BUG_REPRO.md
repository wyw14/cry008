# Bug reproduction

## Bug

提醒任务取消后仍会保存通知并产生审计副作用。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestCanceledReminderWritesNothing$ -count=1
```

## Error

目标测试失败；Bugfix 基线连续运行 20 次均失败，Gold 修复后连续 20 次通过。
