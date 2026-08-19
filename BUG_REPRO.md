# BUG_REPRO

## 现象

run 变量预检把完全合法的 run 也拦下来了：工作流的条件只用到 `mode` 和 `dry-run`，两个变量都给齐了，
`validate.Vars(wf, vars)` 仍然返回错误，错误文本是 `validate: workflow "ingest" has 0 issue(s):`——
0 个问题却是一个非 nil 的 error；一个完全没有条件的工作流传 nil 变量表也照样报错。

另外 `wf.ConditionVars()` 把 `state.a` 也列成了 run 必须声明的变量。

## 复现步骤

1. 把评分用例写进 `internal/validate/zz_verify_test.go`（内容见 `_v6/bug7/zz_verify_test.go`）。
2. `GOTOOLCHAIN=local go test ./internal/validate -run TestVerify -count=20`。
3. 20 遍全部失败。

## 实际输出

```
$ GOTOOLCHAIN=local go test ./internal/validate -run TestVerify
--- FAIL: TestVerifyVarsAcceptsACompleteRun (0.00s)
    zz_verify_test.go:32: ConditionVars() = [dry-run mode state.a], want [dry-run mode]
FAIL
FAIL	flowmesh/internal/validate	0.004s
FAIL
```

## 期望行为

变量齐全（或没有条件）时 `Vars` 返回 nil；缺变量时返回带对应 issue 的 `*validate.Error`；`ConditionVars` 只列出 run 真正需要声明的变量。

## 影响范围

`validate.Vars` / `validate.CollectVars` 与 `model.Workflow.ConditionVars`。
