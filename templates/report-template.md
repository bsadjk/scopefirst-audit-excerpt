# Report Template Skeleton / 报告模板骨架

> Fill every section. No evidence = not done. 每节必填，没证据=没做。

## Title / 标题
[Asset] [Bug class] allows [actor] to [impact] — one line, no hype.

## Summary / 摘要
2-3 sentences: what, where, impact. 两三句说清什么/在哪/影响。

## Scope & authorization / 范围与授权
- Official rules link + verified date:
- Exact asset in scope:
- Test account/environment used:

## Harm chain / 危害链
Actor → precondition → action → victim → quantifiable loss.
攻击者→前提→动作→受害者→可量化损失。

## Steps to reproduce / 复现步骤
1. ...
2. ...
Expected vs actual / 预期 vs 实际:

## Evidence / 证据
- Request/response or tx hashes (redact secrets):
- Screenshots/video timestamps:
- Version/commit deployed:

## Negative control / 阴性对照
Same steps without the trigger → no impact. Show both.
去掉触发条件同步骤→无影响，两边都贴。

## Severity rationale / 定级理由
Tier claimed + why, mapped to official tier table. Honest grading.
按官方档位表诚实定级，不夸大。

## Fix guidance / 修复建议
Root-cause fix + same-sink entries to check. 根因修复+同汇入口。

## Dedup statement / 去重声明
Known/audit/disclosure checked on [date], sources: ...
