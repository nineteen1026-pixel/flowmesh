# BUG_REPRO

## 现象

批量导出/导入快照会把脏数据写进 store：
`codec.EncodeAll` 遇到批次里缺失的 run（nil）不报错，照样产出一条快照；
这条快照被 `Memory.Import` 导入后，store 里多出一条没有 id、状态 pending 的记录，
`Import` 返回的 saved 计数把它也算上了，之后 `Len()` / `IDs()` / `List()` 全被污染。

## 复现步骤

1. 把评分用例写进 `internal/store/zz_verify_test.go`（内容见 `_v6/bug6/zz_verify_test.go`）。
2. `GOTOOLCHAIN=local go test ./internal/store -run TestVerify -count=20`。
3. 20 遍全部失败。

## 实际输出

```
$ GOTOOLCHAIN=local go test ./internal/store -run TestVerify
--- FAIL: TestVerifySnapshotBatchRejectsEmptyRuns (0.00s)
    zz_verify_test.go:26: EncodeAll with a missing run error = <nil>, want codec.ErrNilRun
FAIL
FAIL	flowmesh/internal/store	0.004s
FAIL
```

## 期望行为

`codec.EncodeAll` 对缺失的 run 返回 `codec.ErrNilRun`；`Memory.Import` 对没有 id 的快照返回 `store.ErrEmptyID`，并且一条都不写进 store。

## 影响范围

`store.Memory.Import`、`codec.EncodeAll`，以及所有读 store 的接口（`Len`/`IDs`/`List`/`GET /api/runs`）。
