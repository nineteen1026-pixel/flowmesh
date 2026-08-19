# BUG_REPRO

## 现象

按 newest-first 取日志会丢条目、也会重复条目：缓冲区里顺序写入 4 条（seq 1..4），
`Ring.Newest` 返回的 seq 序列是 `[4 3 3 4]`。

`GET /api/logs?run_id=r1&limit=2` 的分页页脚也不对：这次只匹配到 2 条、一页就取完了，
`page.total` 报的却是整个缓冲区的行数，还附带一个 `next_cursor`，客户端照着翻会拿到空页。

## 复现步骤

1. 把评分用例写进 `internal/logbuf/zz_verify_test.go`（内容见 `_v6/bug4/zz_verify_test.go`）。
2. `GOTOOLCHAIN=local go test ./internal/logbuf -run TestVerify -count=20`。
3. 20 遍全部失败。

## 实际输出

```
$ GOTOOLCHAIN=local go test ./internal/logbuf -run TestVerify
--- FAIL: TestVerifyNewestFirstLogPage (0.00s)
    zz_verify_test.go:48: Newest sequence numbers = [4 3 3 4], want [4 3 2 1]
FAIL
FAIL	flowmesh/internal/logbuf	0.006s
FAIL
```

## 期望行为

newest-first 结果是原集合的严格倒序（每条恰好出现一次）；`page.total` 等于本次匹配到的条目数，一页取完时不再给 `next_cursor`。

## 影响范围

`logbuf.Ring.Newest` 以及 `GET /api/logs` 的响应体（entries 与 page）。
