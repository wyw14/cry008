# Bug reproduction

## Bug

家长和教师查询时会看到其他班级幼儿的健康申报。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestParentAndTeacherDataScopes$ -count=1
```

## Error

目标测试失败；Bugfix 基线连续运行 20 次均失败，Gold 修复后连续 20 次通过。
