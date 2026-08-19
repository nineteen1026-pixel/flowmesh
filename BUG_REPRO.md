# BUG_REPRO

## 现象

状态跃迁失败的错误没法再按类型/哨兵分类：
`errors.Is(err, state.ErrIllegalTransition)` 对 `state.Advance(succeeded, running)` 返回的错误是 false；
同一个错误从 hook 回调里返回、经 `Chain.Fire` 聚合之后，`errors.As(err, **state.TransitionError)` 也是 false。
上层靠这两个判断决定要不要告警，现在全部落到 default 分支。

## 复现步骤

1. 把评分用例写进 `internal/hook/zz_verify_test.go`（内容见 `_v6/bug8/zz_verify_test.go`）。
2. `GOTOOLCHAIN=local go test ./internal/hook -run TestVerify -count=20`。
3. 20 遍全部失败。

## 实际输出

```
$ GOTOOLCHAIN=local go test ./internal/hook -run TestVerify
--- FAIL: TestVerifyHookFailuresStayInspectable (0.00s)
    zz_verify_test.go:20: errors.Is(state: illegal transition succeeded -> running, state.ErrIllegalTransition) = false
FAIL
FAIL	flowmesh/internal/hook	0.003s
FAIL
```

## 期望行为

`errors.Is` 能匹配到 `state.ErrIllegalTransition`，`errors.As` 能从 hook 的聚合错误里取出 `*state.TransitionError`（含 From/To 字段）。

## 影响范围

`hook.Chain.Fire` 返回的聚合错误与 `state.Advance` / `state.TransitionError` 的可判定性。
