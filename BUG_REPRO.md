# BUG_REPRO

## 现象

把事件总线的计数镜像进 metrics 之后，计数和总线自己报的数对不上：
总线只发布了 6 条事件，连续调用 3 次 `bus.ExportTo(reg)` 之后 `events_published` 变成 18，
`events_dropped` 同样翻倍——导出这个动作本身不该改变数值。

另外，在有 goroutine 持续 `Publish` 的同时调用 `ExportTo`，`go test -race` 会判定用例失败。

## 复现步骤

1. 把评分用例写进 `internal/event/zz_verify_test.go`（内容见 `_v6/bug2/zz_verify_test.go`）。
2. `GOTOOLCHAIN=local go test -race ./internal/event -run TestVerify -count=20`。
3. 20 遍全部失败。

## 实际输出

```
$ GOTOOLCHAIN=local go test ./internal/event -run TestVerify
--- FAIL: TestVerifyExportedCountersMatchTheBus (0.00s)
    zz_verify_test.go:30: events_published = 18 (present true) after 3 exports, want 6
FAIL
FAIL	flowmesh/internal/event	0.003s
FAIL
```

## 期望行为

`ExportTo` 是幂等的：无论调用多少次、有没有并发发布，`events_published` 恒等于 `bus.Sequence()`，`events_dropped` 恒等于 `bus.Dropped()`，并且并发调用不触发 race。

## 影响范围

`event.Bus.ExportTo` 以及 metrics 注册表里镜像出来的 `events_published` / `events_dropped` 两个计数。
