# False Positives & Known-Dedup / 常见误报与 known 去重

## Classic false positives / 经典误报
- Self-XSS / self-harm only — no victim, no report. 只有自己中招不算。
- Missing headers with no exploitable chain. 缺头无利用链多为信息级。
- Rate-limit absence on non-sensitive endpoints. 非敏感接口无限流。
- Version banner ≠ vulnerable; verify deployed code. 版本号≠有洞，核部署。
- Scanner output unverified by hand. 扫描器输出未手工验证。
- Theoretical impact needing privileged precondition. 需特权前提的理论影响。
- Best-practice deviation with no harm chain. 偏离最佳实践但无危害链。

## Dedup root-cause key / 去重根因键
Duplicate = same **component + function + bug class**, regardless of title.
重复看根因三元组，不看标题像不像。

- Same root cause, version ≥ fixed, fork not eating fix → fix-variant, escalate.
  同根因但部署未吃修复→修复变体，升级评估。
- Same sink, different entry → list all entries in one report.
  同汇不同入口→一份报告列全。
- Missing fields → hold as unknown, do not auto-judge.
  字段缺失→挂未知，不自动判重。

## Before submitting / 提交前
- [ ] Current version still vulnerable / 当前版仍可复现
- [ ] Not in known/audit/disclosure / 不在已知/审计/披露里
- [ ] Harm quantified, negative control attached / 危害量化+阴性对照
