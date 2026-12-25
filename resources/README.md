# Aggregated Resource Library — Authorized Audit (EN index)

Checked: 2026-12-25. Compilation of public links + own one-line summaries only.
No copyrighted full text, no paid content, no earnings promise. Authorized targets only.
Always re-read the official program policy/scope/KYC/payout terms before any test;
headline bounty caps never enter EV. License notes are pointers — verify upstream.

Parts: 1 platforms · 2 reports · 3 tools · 4 learning · 5 own templates. CSV: `resources.csv` (53 entries).

## 1-platforms — Platform rules & bounty directories / 官方平台规则/赏金表链接库

| Name | Link | Own summary (EN) | 自写摘要 | License note | Use |
|---|---|---|---|---|---|
| HackerOne | https://www.hackerone.com/ | Large Web2 bounty directory; read each program policy/scope before testing. | 大型 Web2 赏金目录；测试前逐项目读政策与范围。 | Link only; program terms apply | scope/eligibility |
| Bugcrowd | https://www.bugcrowd.com/ | Managed Web2/mobile programs; priority ratings differ per brief. | 托管型 Web2/移动项目；等级按各 brief。 | Link only; program terms apply | scope/eligibility |
| Intigriti | https://www.intigriti.com/ | EU-leaning platform; check researcher terms and payout route. | 偏欧洲平台；核研究者条款与收款路径。 | Link only; program terms apply | scope/eligibility |
| YesWeHack | https://www.yeswehack.com/ | EU platform with public/private programs; verify KYC per program. | 欧洲平台，公开/私有项目；逐项目核 KYC。 | Link only; program terms apply | scope/eligibility |
| Immunefi | https://immunefi.com/ | Web3 bounty marketplace; headline caps are not reachable EV. | Web3 赏金市场；标题上限不等于可达 EV。 | Link only; program terms apply | EV/scope |
| HackenProof | https://hackenproof.com/ | Web3/exchange programs; triage model varies by program. | Web3/交易所项目；分诊模式逐项目不同。 | Link only; program terms apply | EV/scope |
| Sherlock | https://www.sherlock.xyz/ | Audit-linked contests/bounties; check stake and eligibility rules. | 审计关联竞赛/赏金；核质押与资格规则。 | Link only; program terms apply | contest |
| Cantina | https://cantina.xyz/ | Web3 competitions/bounties; read judging and payout terms first. | Web3 竞赛/赏金；先读评审与付款条款。 | Link only; program terms apply | contest |
| CodeHawks (Cyfrin) | https://codehawks.cyfrin.io/ | Competitive audits for learning Solidity review workflow. | 竞赛审计，适合练 Solidity 审查流程。 | Link only; program terms apply | contest/learning |
| Code4rena (wind-down note) | https://code4rena.com/ | Search 2026-12-25 indicates May 2026 wind-down/migration; verify current status before relying. | 2026-12-25 检索显示 2026-05 关停/迁移；使用前核现状。 | Link only; verify status | caution |
| GitHub Security Advisories | https://github.com/advisories | Public advisory database for known-issue/dedup checks. | 公开公告库，用于 known/去重核查。 | Link only; advisory terms apply | dedup |
| CVE Program | https://www.cve.org/ | Canonical CVE records; check duplicates before claiming novelty. | CVE 官方记录；声称新颖前先查重。 | Link only | dedup |
| NVD | https://nvd.nist.gov/ | NIST vulnerability database with severity references. | NIST 漏洞库，含严重度参考。 | Link only | dedup/severity |

## 2-reports — Public reports & post-mortems index / 公开审计报告/复盘索引

| Name | Link | Own summary (EN) | 自写摘要 | License note | Use |
|---|---|---|---|---|---|
| Trail of Bits publications | https://www.trailofbits.com/ | Public audit/research index; study report structure, do not copy text. | 公开审计/研究索引；学结构，不抄文本。 | Link only; all rights reserved unless stated | report craft |
| OpenZeppelin audits | https://www.openzeppelin.com/security-audits | Public smart-contract audit reports index. | 公开智能合约审计报告索引。 | Link only | report craft |
| Consensys Diligence | https://consensys.io/diligence/audits/ | Public audit reports and methodology pages. | 公开审计报告与方法页。 | Link only | report craft |
| CertiK Skynet / reports | https://skynet.certik.com/ | Project security profiles; verify claims against primary sources. | 项目安全档案；结论回主源核。 | Link only | recon |
| Rekt News | https://rekt.news/ | Incident post-mortems index; use for harm-chain patterns only. | 事故复盘索引；只借危害链模式。 | Link only | harm chain |
| SlowMist Hacked | https://hacked.slowmist.io/ | Incident database for loss-pattern research. | 事故数据库，研究损失模式。 | Link only | harm chain |
| OWASP Cheat Sheet Series | https://cheatsheetseries.owasp.org/ | Per-topic secure-design sheets; CC-BY-SA-4.0, attribute if adapting. | 分主题安全设计页；CC-BY-SA-4.0，改编须署名同许可。 | CC-BY-SA-4.0 (upstream) | design checks |
| OWASP WSTG | https://owasp.org/www-project-web-security-testing-guide/ | Web testing methodology reference. | Web 测试方法论参考。 | Check upstream license | method |
| SWC Registry | https://swcregistry.io/ | Smart-contract weakness taxonomy for naming bug classes. | 智能合约弱点分类，用于命名 bug 类。 | Link only; check upstream | taxonomy |
| Ethernaut | https://ethernaut.openzeppelin.com/ | Hands-on Solidity challenge levels in a sandbox. | 沙盒 Solidity 挑战关卡。 | Link only | practice |
| Damn Vulnerable DeFi | https://www.damnvulnerabledefi.xyz/ | DeFi exploit exercises in local/sandbox settings only. | DeFi 利用练习，仅本地/沙盒。 | Link only; check repo license | practice |

## 3-tools — Tools: static / supply-chain / dedup / 工具清单（静态/供应链/去重）

| Name | Link | Own summary (EN) | 自写摘要 | License note | Use |
|---|---|---|---|---|---|
| Slither | https://github.com/crytic/slither | Solidity/Vyper static analysis detectors + Python API. | Solidity/Vyper 静态分析检测器+Python API。 | AGPL-3.0 (upstream, verify) | static |
| Echidna | https://github.com/crytic/echidna | Property-based fuzzing for Ethereum contracts. | 以太坊合约属性模糊测试。 | Check repo license | fuzz |
| Foundry | https://github.com/foundry-rs/foundry | Forge/Cast/Anvil toolchain for local tests and PoC. | Forge/Cast/Anvil，本地测试与 PoC。 | Check repo license | PoC |
| Semgrep | https://semgrep.dev/ | Pattern/taint SAST across languages; rules licensing varies. | 多语言模式/污点 SAST；规则许可不一。 | Check upstream/rules license | static |
| CodeQL | https://codeql.github.com/ | Query code as data for variant analysis. | 把代码当数据查询，做变体分析。 | Check upstream terms | static |
| OWASP ZAP | https://www.zaproxy.org/ | Open-source web proxy/scanner for authorized targets only. | 开源 Web 代理/扫描，仅授权目标。 | Apache-2.0 (verify upstream) | web |
| Burp Suite Community | https://portswigger.net/burp/communitydownload | Manual web testing proxy; authorized targets only. | 手动 Web 测试代理；仅授权目标。 | Proprietary free tier | web |
| Gitleaks | https://github.com/gitleaks/gitleaks | Secret scanning in repos/history for supply-chain checks. | 仓库/历史密钥扫描，供应链核查。 | MIT (verify upstream) | supply-chain |
| Trivy | https://github.com/aquasecurity/trivy | Vulnerability/secret/IaC scanning for dependencies/images. | 依赖/镜像漏洞密钥 IaC 扫描。 | Apache-2.0 (verify upstream) | supply-chain |
| OSV-Scanner | https://github.com/google/osv-scanner | Open-source vulnerability scanning against OSV data. | 基于 OSV 数据的开源漏洞扫描。 | Apache-2.0 (verify upstream) | supply-chain |
| Dependabot | https://github.com/dependabot | GitHub dependency alerts/updates for own repos. | 自有仓库依赖告警/更新。 | GitHub terms | supply-chain |
| Solhint | https://github.com/protofire/solhint | Solidity lint/security style checks. | Solidity lint/安全风格检查。 | Check repo license | static |
| Wake | https://github.com/Ackee-Blockchain/wake | Solidity dev/testing/fuzz framework. | Solidity 开发/测试/模糊框架。 | Check repo license | static/fuzz |

## 4-learning — Learning paths & free courses / 学习路线/免费课程

| Name | Link | Own summary (EN) | 自写摘要 | License note | Use |
|---|---|---|---|---|---|
| PortSwigger Web Security Academy | https://portswigger.net/web-security | Free web vuln lessons + labs; best first web path. | 免费 Web 漏洞课+靶场；Web 入门首选。 | Free account; upstream terms | web learning |
| OWASP Top 10 | https://owasp.org/www-project-top-ten/ | Risk taxonomy baseline for web/API. | Web/API 风险分类基线。 | Check upstream license | taxonomy |
| Cyfrin Updraft | https://updraft.cyfrin.io/ | Solidity/security courses, free tiers vary. | Solidity/安全课程，免费层不一。 | Upstream terms | solidity |
| Patrick Collins / Cyfrin GitHub | https://github.com/Cyfrin | Open course repos and audit examples index. | 开放课程仓与审计示例索引。 | Per-repo license | solidity |
| Solidity Docs | https://docs.soliditylang.org/ | Language reference; check version-specific semantics. | 语言参考；注意版本语义差异。 | Check upstream license | reference |
| Ethereum.org developers | https://ethereum.org/en/developers/ | Protocol/EVM learning hub. | 协议/EVM 学习枢纽。 | Check upstream license | reference |
| HackerOne Hacktivity | https://hackerone.com/hacktivity | Disclosed reports index; learn triage language, no copying. | 已披露报告索引；学分诊措辞，不抄。 | Link only | report craft |
| Bugcrowd University | https://www.bugcrowd.com/hackers/bugcrowd-university/ | Platform training resources; verify current availability. | 平台培训资源；核当前可用性。 | Upstream terms | learning |
| Intigriti Learn | https://www.intigriti.com/learn | Researcher learning articles; verify current availability. | 研究者学习文章；核当前可用性。 | Upstream terms | learning |
| Trail of Bits blog | https://blog.trailofbits.com/ | Deep technical research posts index. | 深度技术研究索引。 | Link only | research |
| Security Alliance frameworks | https://frameworks.securityalliance.dev/ | Web3 security frameworks/checklists index. | Web3 安全框架/清单索引。 | Check upstream license | checklists |

## 5-templates-own — Own templates & checklists / 模板/清单自写版

| Name | Link | Own summary (EN) | 自写摘要 | License note | Use |
|---|---|---|---|---|---|
| EV scoring template (own) | templates-own/ev-scoring-template.csv | Own CSV: reachable tier, caps, discretion discount, verdict. | 自写 CSV：可达档、封顶、裁量折扣、结论。 | Own work; pack license | template |
| Scope three-checks (own) | templates-own/scope-three-checks.md | Own bilingual eligibility/known/harm-chain checklist. | 自写双语资格/known/危害链清单。 | Own work; pack license | template |
| Report template (own) | templates-own/report-template.md | Own report skeleton with negative control + dedup statement. | 自写报告骨架，含阴性对照+去重声明。 | Own work; pack license | template |
| False positives & dedup (own) | templates-own/false-positives-known-dedup.md | Own false-positive/known dedup checklist. | 自写误报/known 去重清单。 | Own work; pack license | template |
| Resource tracker (own) | resources.csv | This index as CSV for filtering by part/use/license. | 本索引 CSV，可按部分/用途/许可筛选。 | Own compilation; links upstream | template |

