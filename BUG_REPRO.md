# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

唯一舱位因原订舱超时被释放后，候补队列中较晚缴纳保证金的货主先获得了舱位，较早缴款的货主仍留在候补。请修复，使释放舱位始终按保证金到账时间从早到晚分配，同时保持货物类型匹配和舱位状态流转不变。

## 含 Bug 版本

- 仓库：vance1028/northglass-01
- 仓库地址：https://github.com/vance1028/northglass-01.git
- parent SHA：2e68ff188bb926b6d1050487e1530d00016ecd50

## 复现步骤

```bash
git clone -- https://github.com/vance1028/northglass-01.git bug-repro
cd bug-repro
git checkout --detach 2e68ff188bb926b6d1050487e1530d00016ecd50
go test ./internal/app -run TestReleaseOverdue_AssignsWaitlistByDepositTime -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/app -run TestReleaseOverdue_AssignsWaitlistByDepositTime -count=1 -v
=== RUN   TestReleaseOverdue_AssignsWaitlistByDepositTime
    service_test.go:166: earliest waitlist entry not fulfilled: booking wl-w1 not found
--- FAIL: TestReleaseOverdue_AssignsWaitlistByDepositTime (0.00s)
FAIL
FAIL	github.com/arcticexpress/coldchain/internal/app	0.004s
FAIL

```

stderr：

```text
warning: internal/app/service_test.go has type 100755, expected 100644
warning: internal/app/service_test.go has type 100755, expected 100644

```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/app -run TestReleaseOverdue_AssignsWaitlistByDepositTime -count=1 -v
=== RUN   TestReleaseOverdue_AssignsWaitlistByDepositTime
    service_test.go:166: earliest waitlist entry not fulfilled: booking wl-w1 not found
--- FAIL: TestReleaseOverdue_AssignsWaitlistByDepositTime (0.03s)
FAIL
FAIL	github.com/arcticexpress/coldchain/internal/app	0.128s
FAIL

```

stderr：

```text
warning: internal/app/service_test.go has type 100755, expected 100644
warning: internal/app/service_test.go has type 100755, expected 100644

```

## 通过条件

定向测试证明较早缴款的候补申请优先获得释放舱位；internal/app、全量测试、构建和 vet 全部通过，现有舱位隔离与状态流转无回归。
