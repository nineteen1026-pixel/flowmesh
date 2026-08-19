# BUG_REPRO

## 现象

用处理器表批量注册时，表里有一个不可用（nil）的条目不会被报出来：
`RegisterTable(registry.Table{"good": h, "broken": nil})` 返回 nil，注册表里只多了 `good`。

受它影响，内置示例工作流缺处理器：`sample.Registry(...).Has("notify")` 是 false，
`notify` 任务被兜底的 no-op 处理器接走，`Output` 不是 `"1 message"`。

## 复现步骤

1. 把评分用例写进 `internal/registry/zz_verify_test.go`（内容见 `_v6/bug5/zz_verify_test.go`）。
2. `GOTOOLCHAIN=local go test ./internal/registry -run TestVerify -count=20`。
3. 20 遍全部失败。

## 实际输出

```
$ GOTOOLCHAIN=local go test ./internal/registry -run TestVerify
--- FAIL: TestVerifyHandlerTableInstallsEveryType (0.00s)
    zz_verify_test.go:27: RegisterTable with an unusable entry error = <nil>, want ErrNilHandler (types now [good])
FAIL
FAIL	flowmesh/internal/registry	0.003s
FAIL
```

## 期望行为

表里出现不可用条目时 `RegisterTable` 返回 `registry.ErrNilHandler`；示例工作流用到的每个任务类型都有自己显式注册的处理器。

## 影响范围

`registry.Registry.RegisterTable` 与 `sample.Registry` / `sample.Table` 构造出的处理器集合。
