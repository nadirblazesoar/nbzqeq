> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

# autowq

For continuous operation and failure recovery, see the [reliable automation guide](docs/reliable-automation.md). macOS 0.2.25 ships a new native settings and research window; both the full and light packages are signed and Apple-notarized, and include multi-lane research and batch settings.

[English](README.en.md) | 简体中文

**Official site: [autowq.octoooo.com](https://autowq.octoooo.com)** — product overview, macOS DMG downloads, and a quick-start guide.

A WorldQuant BRAIN research workflow that runs locally: the model proposes hypotheses → different providers review them → limited backtests → diagnostics on real results → complementary signal research → pre-submission acceptance. You control the models, budget, evidence, and queue — nothing depends on a chat window staying online.

**A research tool, not a promise of returns.** Passing platform screening, formal submission acceptance, consultant eligibility, and actual payment are all distinct states. Automated research does not automatically grant formal submission permission.

## How to use it: one tool, two phases

**Phase one · [Reach Gold fast](https://autowq.octoooo.com/#reach-gold)** — for those just starting out in BRAIN research or not yet at Gold. The first-run wizard opens with a three-screen introduction (where compute comes from, how the journey works, where you're starting), then detects providers, generates a config, and launches login; within the budget and authorization window you set, a controlled loop automatically advances "propose hypotheses → cross-provider review → limited backtests," and real results, failure reasons, and platform receipts are all recorded exactly as they are; qualifying candidates pass pre-submission acceptance, and once receipts are checked, move on to the next round. Research usage can all fall within the surplus tokens of providers you already subscribe to (the free APIs are enough to start), with no extra pay-as-you-go costs. Gold is determined cumulatively by the platform based on Alpha and OS performance — there is no fixed number of days. The author's own experience (a 2026-09 historical case, not a guarantee for everyone): the account reached Gold on day 5 after installation.

**Phase two · [Keep improving after Gold](https://autowq.octoooo.com/#after-gold)** — no reinstall, no logging in again; just choose "I'm already Gold or a consultant" as the wizard's starting point to skip the beginner walkthrough and go straight to settings. The continuous research framework turns local history into testable suggestions for the next round: identify a research question → pinpoint the evidence gap → gather bounded evidence within authorization → run a small, testable experiment → re-evaluate as new results arrive → feed lessons and counterexamples back in. Improvements only count when compared at the same budget, and failures and unknowns are archived just the same; the tray's "Research progress" reads directly from your authorization window, learning state,
高级模式提供规范 JSON、CLI 分步骤编辑和自然语言 AI 编辑草稿；可以调整角色路由、补充 Prompt、模拟/反馈开关和有限组合。统一通过 `workflow validate/diff/apply` 应用，预算和提交质量门槛继续生效。

```bash
./wq providers list
./wq providers models devin
./wq workflow init --output config/workflow.draft.json
./wq workflow edit config/workflow.draft.json --output config/workflow.edited.json
```

接下来请按 **[完整 onboarding 操作单（中英双语）](docs/onboarding.md)** 完成：本人登录 → 本地预算/期限 → BRAIN 登录与权限 → 字段证据 → 单轮真实核验 → 安装调度。初始模型、API、自动研究和提交全部关闭，数据证据模板故意保持未验证。

## 能做什么

- 显式选择本地模型和角色；任务冻结自己的路由快照。
- 真实模拟、GET 轮询和结果入账；POST 结果未知时停止重发。
- 失败原因反馈、时间分段资料、日 PnL 相关性与有限组合实验。
- 逐候选正式提交：研究验收、最新平台检查、单次 POST、真实接收状态核验。
- 中英双语任务进度、token 及费用来源；未知费用不记作零。
- 受限并发：`autopilot.concurrent_lanes`（1–8，默认 1）控制同时开放的研究泳道数，每条泳道仍是完整的研究→审查→模拟；同一渠道同一时刻只有一个调用（忙时排队等待，不烧重试），平台模拟与提交仍严格串行。预算、授权期限、平台限流、崩溃恢复与去重不变，UNKNOWN 一律全局冻结。泳道渠道默认按预设路由自动错开；`autopilot.lane_pins`（如 `{"2": {"research": "zcode", "review": "grok"}}`，泳道号从 0 起）可把某条泳道固定为指定「研究→审查」对——渠道不可用时该泳道等待而不换对，托盘/菜单栏的「泳道固定」菜单亦可直接设置。
- macOS 菜单栏 / Windows 托盘（实验性）：状态、轮次历史与已提交 Alpha，切换路由预设、渠道与频率上限，绑定/核验 BRAIN 账号（拉起终端完成登录，密码不保存），提交成功或任务失败时系统通知。

## 常用命令

```sh
./wq help
./wq help export
./wq --version
./wq login                         # BRAIN登录，显示注册链接
./wq onboard --login-only          # 继续初始化登录
./wq export --kind summary --output exports/summary.json
./wq export --kind results --format csv --output exports/results.csv
./wq brain fields --datasets           # 只读字段目录快照，按数据集汇总
./wq policy roles                      # 查看模型可用的抽象角色与预登记变体
```

扩展研究范围不需要改代码：`wq brain field-evidence` 生成字段证据，`wq policy add-role` 把已核验字段登记为模型可见的抽象角色；策略里的 `setting_variants` 让每轮同时回测少量预登记的 decay/中性化变体，全部结果入账。见[运行手册](docs/operations.md)。

导出支持summary/tasks/results和JSON/CSV；结果默认排除合成数据，任务导出仅含允许的状态字段。不会导出Cookie、密码、任务输入或证据文件路径，不覆盖同名文件。导出包含你的研究状态/指标，仅保存在本地；`exports/`被Git忽略。

## 查看与停止

```sh
./wq onboard --list                 # 仅检测宿主CLI，不修改配置
./wq preset show
./wq autopilot status
./wq autopilot feedback             # 中文诊断；--json供程序读取
./wq tasks
./wq autopilot stop                 # 停止补充新轮次
./wq pause --reason "manual pause" # 暂停队列及本地模型调用
```

模型登录失效、人机校验、UNKNOWN 请求和授权到期可能需要本人处理。Mac 休眠或服务器停机期间不会运行。当前没有全自动研究验收、现金交易、签约或长期盈利保证。

## 开发与文档

```sh
PYTHONPATH=src python3 -m unittest discover -s tests
```

- [首次使用与模型选择](docs/onboarding.md)
- [运行、配置、提交与恢复](docs/operations.md)
- [Linux / Windows 部署（含实验性原生 Windows 托盘）](docs/linux-windows.md)
- [架构与数据边界](docs/architecture.md)
- [第三方与许可](NOTICE.md)

配置、Cookie、真实 Alpha、数据库、模型输出、运行日志和个人研究档案不进入 Git。`fixtures/` 仅含合成数据，不能作为真实研究成绩。源码备份不等于运行状态备份。

本项目非 WorldQuant 官方产品。本项目以 Apache License 2.0 开源（见 LICENSE 与 NOTICE.md）；公开发布前需由维护者核查完整 Git 历史与第三方内容。

全历史复盘支持手动与自动触发：`./wq auto-research report`、`./wq auto-research run`；设置周期见[Auto Research说明](docs/auto-research.md)。不同渠道复核后，固定指导语进入后续研究与审查Prompt，预算和质量门槛不变。

---

<p align="center">
  <a href="https://www.octoooo.com"><img src="https://octoooo.com/site-assets/favicon-64.png" width="30" alt="OctoLab 五瓣标"></a><br>
  <sub>By <a href="https://www.octoooo.com"><b>OctoLab 千手实验室</b></a> · 那里还有更多有趣的项目，对各种合作保持开放</sub>
</p>

### 历史驱动研究

新增本地实验谱系、追加式反馈、带反例的 shadow 规则和单调用多计划筛选。沿用原预算、审查与提交边界；软件验证不代表 Alpha 质量提升。配置、回放、冻结实验和只读反馈刷新见 [Research learning](RESEARCH_LEARNING.md)。

## 参与共建

欢迎提 [Issue](https://github.com/Octo-o-o-o/autowq/issues) 和 [PR](https://github.com/Octo-o-o-o/autowq/pulls)——Bug、想法、文档勘误、新的研究议题建议都可以，每一个都会认真看。这个项目变得更好，靠的是大家一起动手。

有合作意向？请通过 [OctoLab 千手实验室](https://www.octoooo.com) 或 [GitHub @Octo-o-o-o](https://github.com/Octo-o-o-o) 联系我。


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
