# BUG_REPRO

## 现象

两条等长分支的图（`start` 先连 `zebra` 再连 `apple`），`Plan.CriticalPath` 返回的不是按插入顺序打破平局的那条链：
得到 `[start apple end]`，期望 `[start zebra end]`。

更严重的是查询计划会改动传进去的图：调用之后 `g.Successors("start")` 从 `[zebra apple]` 变成 `[apple zebra]`；
调用方如果改写了 `Successors` 返回的切片，图里的依赖顺序也跟着被改掉。

## 复现步骤

1. 把评分用例写进 `internal/plan/zz_verify_test.go`（内容见 `_v6/bug3/zz_verify_test.go`）。
2. `GOTOOLCHAIN=local go test ./internal/plan -run TestVerify -count=20`。
3. 20 遍全部失败。

## 实际输出

```
$ GOTOOLCHAIN=local go test ./internal/plan -run TestVerify
--- FAIL: TestVerifyCriticalPathIsStableAndLeavesTheGraphAlone (0.00s)
    zz_verify_test.go:44: CriticalPath() = [start apple end], want [start zebra end] (ties break by insertion order)
FAIL
FAIL	flowmesh/internal/plan	0.003s
FAIL
```

## 期望行为

关键路径按插入顺序打破平局；查询计划前后图完全不变；`Graph.Successors` 返回的切片是调用方私有的副本。

## 影响范围

`plan.Plan.CriticalPath` 与 `dag.Graph.Successors`（以及一切依赖后继顺序的下游查询）。
