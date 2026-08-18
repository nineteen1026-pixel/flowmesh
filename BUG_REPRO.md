# BUG_REPRO

## 现象

给某个任务类型单独配了 per-key 并发上限之后，整个 run 的全局并发预算就不再生效了：
全局容量只有 2 的 limiter 能连续发出 3 个令牌，第 3 次 `TryAcquire` 返回 nil 而不是 `*limits.BusyError`，
此时 `InUse()` 已经是 3、`Global()` 还是 2。

拿同一个 limiter 去调度一个含 24 个并行任务的 workflow 时，同时在跑的任务数远远超过预算，
并且 `limiter.Stats().Rejected` 从 0 涨到几百（正常情况下这个数应该是 0）。
不配 per-key 上限时看不到这个现象。

## 复现步骤

1. 把评分用例写进 `internal/limits/zz_verify_test.go`（内容见 `_v6/bug1/zz_verify_test.go`）。
2. `GOTOOLCHAIN=local go test -race ./internal/limits -run TestVerify -count=20`。
3. 20 遍全部失败，第一个断言就挂在“第 3 次 TryAcquire 没有报 BusyError”。

## 实际输出

```
$ GOTOOLCHAIN=local go test ./internal/limits -run TestVerify
--- FAIL: TestVerifyGlobalBudgetHoldsWithPerKeyLimits (0.00s)
    zz_verify_test.go:34: third acquire error = <nil>, want *limits.BusyError (global 2, in use 3)
FAIL
FAIL	flowmesh/internal/limits	0.004s
FAIL
```

## 期望行为

全局预算必须无条件生效：不管有没有 per-key 上限，同时发出的令牌数不超过 `Global()`，调度器批次的扇出也不超过这个预算（因此不会出现被拒绝的抢令牌）。

## 影响范围

`limits.Limiter.TryAcquire` / `Limiter.Stats`，以及所有通过 `schedule.Scheduler.Run` 执行工作流的调用方。
