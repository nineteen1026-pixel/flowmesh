# BUG_REPRO

## 现象

翻页会跳过记录、也会重复记录：
`cursor.New(0, 5)` 这一页实际只返回 3 行时，`c.Next(3, 12)` 给出的下一页 offset 是 5 而不是 3，中间两行永远翻不到；
keyset 翻页同样错位：store 里从新到旧是 r5 r4 r3 r2 r1，`m.After("r3", 2)` 返回 `[r3 r2]`（锚点自己又出现一次），
`m.After("r1", 2)` 也不是空页。

## 复现步骤

1. 把评分用例写进 `internal/cursor/zz_verify_test.go`（内容见 `_v6/bug9/zz_verify_test.go`）。
2. `GOTOOLCHAIN=local go test ./internal/cursor -run TestVerify -count=20`。
3. 20 遍全部失败。

## 实际输出

```
$ GOTOOLCHAIN=local go test ./internal/cursor -run TestVerify
--- FAIL: TestVerifyPagingVisitsEveryRunOnce (0.00s)
    zz_verify_test.go:32: Next(3, 12) = djE6NTo1Ojk3MjRkYTQ0, want offset 3 limit 5
FAIL
FAIL	flowmesh/internal/cursor	0.003s
FAIL
```

## 期望行为

`Cursor.Next` 按本页真实返回的行数推进偏移；`Memory.After` 从锚点的下一条开始，锚点是最后一条时返回空页。

## 影响范围

`cursor.Cursor.Next`（以及所有带 next_cursor 的列表接口）与 `store.Memory.After`。
