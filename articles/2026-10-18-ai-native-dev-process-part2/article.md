---
title: AI Native 软件开发流程的演进（中）——知识工程视角下的软件工程
subtitle: 把规范写成 AI 能执行的知识
date: 2026-10-18
tags:
  - 软件工程
  - 知识工程
  - AI Native
x_series: AI Native 软件开发流程的演进
---

本文是系列第二篇，接上篇《AI Native 软件开发流程的演进（上）》。

# 四、开发环境配置

下面就以 Codex 为例介绍如何真正进入开发工作流，准备一套最小可用环境，**让 AI 能稳定接触真实工作流**，同时不越过安全边界。

## 1、Codex 个性化

全局配置适合沉淀稳定的协作偏好，比如沟通语言、表达方式和基本原则。它能降低每次启动的协作成本，但不能代替项目规则。

以下内容写入 Codex 全局配置，每次都会被携带进入 ReAct 循环：

```text
- 总是称呼我为某用户
- 总是使用简体中文沟通
- 遵循第一性原理
```

“总是称呼我”是一个 Agent 金丝雀测试，用来发现长程任务或 fork 任务中的幻觉或上下文污染：如果 Codex 在 Thinking 和 Action 阶段没有称呼我，甚至称呼错了（这就好比情侣间突然忘了或喊错对方的名字），那么就是需要压缩上下文、开启新 thread 或补充上下文的时候了。

真正决定一个任务能不能执行的，仍然是仓库里的事实与边界。组件在哪、分支是什么、环境能不能用、是否允许部署，这些都应该写进产品仓与组件仓的资产中，而不是只存在于一段全局 Prompt。

## 2、Sandbox & Approval

Sandbox 定义 Agent 技术上允许读取、写入、执行和联网的范围；Approval 定义越过既定边界或执行高风险动作时，由谁批准。前者是能力边界，后者是授权机制。具体配置应遵循最小权限，并根据任务风险逐项放开。

![Approval 策略设置为 On request](./images/approval-on-request.png)

本地开发环境并不等于低风险环境。即使动作发生在本机，只要涉及密钥凭据、不可逆修改就应保留 Approval；授权范围应由风险与可逆性决定，而不是由模型能力决定。

![Sandbox 设置为 Workspace write](./images/sandbox-workspace-write.png)

结合产品仓和组件仓的设计，一般自动放行到工作区读写即可。清晰、低风险、可验证的动作自动化；高风险、不可逆、需要授权的动作明确停下来。

## 3、JetBrains MCP

JetBrains MCP 的价值在于把 IDE 能力结构化暴露给 Codex，对 Java 项目来说，类与方法检索、调用关系、编译、重构、数据库上下文都可以回到真实工程中完成。

![在 JetBrains IDE 中启用 MCP Server，并为 Codex 配置](./images/jetbrains-mcp-setup.png)

JetBrains 暴露了大量工具调用，桥接它可以大幅减少 Codex 重复造轮子的消耗，也避免在代码格式化、特殊字符转义等基础工具稳定性上翻车。

![JetBrains MCP 暴露给 Agent 的工具集](./images/jetbrains-mcp-tools.png)

## 4、Bruno CLI

前面讲到，在当前架构设计下，独立交付 API 是有价值的：API 是一段完整的交付职责，验证稳定的 API 也是验收测试的一部分。

Bruno CLI 可用于 API 的独立测试与归档，同时提供可重复验证的测试用例供人工复查。

```shell
npm install -g @usebruno/cli
```

![Bruno 测试用例以 .bru 文件归档在仓库中](./images/bruno-test-archive-redacted.png)

![在 Bruno 中执行动态名单 API 测试集合](./images/bruno-api-run-redacted.png)

## 5、Computer Use

![Codex 的 Computer Use 设置，Chrome 通过浏览器扩展接入](./images/computer-use-chrome.png)

外部事实不总在本地文件中，比如需求在禅道上，接口文档在 Apifox 中，运行状态在内网测试环境中，问题反馈在企微中。因此，跨越软件形态的 Computer Use 能力很关键。尤其是很多事实存在于 Chrome 里，通过 Chrome Codex Extension，可以让 Codex 具备操作已登录浏览器页面的能力，接触真实页面。

注意，Mac 上的 Computer Use 可以纯后台工作，Windows 上目前只能前台工作，也就是说它会接管屏幕、鼠标、键盘等外设。

## 6、Plugin / Skill

Skill 用于编写一个可复用任务工作流，可以包含说明、脚本、参考资料和资产。Plugin 是可安装、可分发的能力包，可以包含 Skill、MCP、Hooks 等。

选择现成 Plugin 还是编写本地 Skill，取决于分发范围、依赖、治理边界和复用对象。模型能力提升不会自动消除稳定工序、停止条件和验证证据的价值。

比如，基于 Superpowers 扩展设计原则，引用《软件设计的哲学》《Clean Architecture》等书中的观点，避免浅模块、过细粒度的 TDD、只测试 Happy Path 等问题，设计更契合项目的 Skill：

![结合《软件设计的哲学》等书中的原则扩展 Superpowers Skill](./images/superpowers-skill-extension.png)

再比如，参考 RuoYi 等项目的实现，抽象出一个国产化数据库适配 Plugin：

![国产化数据库适配 Plugin 包含的 Skill](./images/db-adapter-plugin-skills.png)

Plugin 可以看作成组的领域能力，Skill 更适合沉淀一个明确工序。它们不是装得越多越好。

一个 Plugin 或 Skill 值不值得保留，只看一件事：它有没有**减少重复的事实收集和操作搬运**。如果一个流程没有稳定输入，没有清楚边界，也没有验证方式，先不要急着封装；先把它跑明白，再决定是否沉淀。

# 五、产品仓与组件仓改造

## 1、产品仓结构

产品仓以产品功能为边界建立聚合仓，组件源码仍然保留在各自 Git 仓中，产品仓只聚合设计与交付过程，包括文档、Registry、Skill、接口测试、交付清单和工具资产。

```text
DSPM/
├─ AGENTS.md                 # 产品入口、任务路由与人工门禁
├─ docs/                     # 架构、组件、交付、规范、测试等长期知识
├─ .codex/registry/          # 组件、版本、交付、环境等 AI 可读事实
├─ .agents/skills/           # 产品级 Skill
├─ api-tests/                # API 契约与可执行测试资产
├─ components/               # 独立组件工作区，源码仍在组件仓提交
├─ releases/ 与 tools/       # 交付编排和辅助工具
└─ ci/
```

产品仓同样纳入 Git 管理。

它管理的不是组件源码，而是**产品研发过程中的上下文**。组件仓可以在本地被聚合到 components/ 目录，却不被产品仓提交；从产品仓启动 Codex 时，Agent 又能看到完整的产品事实。

![规划 DSPM 产品级聚合仓目录](./images/product-repo-layout-redacted.png)

组件保持独立提交边界，同时可以发现产品级资产。

![组件仓与产品仓的规则联动方案](./images/component-repo-rules-redacted.png)

产品仓内的组件与分支关系被显式记录，避免在任务中临时猜测。

![在 Registry 中登记组件分支与本地加载方式](./images/registry-branch-loading-redacted.png)

这样，从原来以组件为单位的版本管理方式变成了以产品为单位的管理方式，上下文更集中，更有利于知识提取与传递。

## 2、产品仓 AGENTS.md

产品仓的 AGENTS.md 不是一大段命令，而是一张任务路由表。它至少要回答四个问题：

- 当前目录是什么，它承接什么，不承接什么
- 跨组件任务从哪里读组件、版本、环境和交付事实
- 进入组件仓之后，哪些规则需要切换
- 哪些动作必须人工确认，哪些动作只允许输出待确认项

DSPM 的产品入口把组件 Registry、版本矩阵、交付清单、开发环境、API 测试与产品级 Skill 指向明确位置。这样 Codex 不会因为看到了所有目录，就误以为可以在任何目录提交。

**【附：仓库指南 全文】**

## 仓库指南

**基本要求**

- 总是使用简体中文沟通。
- 简洁至上，遵守 SOLID 设计原则。
- 本仓库是 DSPM 产品级聚合仓，不直接承接组件源码提交。
- 产品级文档、版本矩阵、交付清单、Agent 资产和 GitLab 编排写入本仓。
- 组件源码修改必须进入 components/<组件名>/ 对应组件仓，并在组件仓内提交。
- AI Native 研发规范以 docs/standards/AI-Native-研发规范.md 为准；不要仅凭模型记忆修改既有业务或架构。
- 涉及既有业务或架构修改时，必须记录人工审批人、审批时间和审批结论；当前采用文档化门禁，不做自动阻断。
- 产品主仓内文档、registry、Skill、脚本和模板等变更应及时提交并推送到远端。
- 产品仓及组件仓提交信息必须使用中文 Github Commit 规范，格式如 feat: 完善多数据源切换实现，避免并发切换错误与事务中异常。

**启动与路由**

- 跨组件任务先读 .codex/registry/component-registry.yaml。
- 产品版本冻结先读 .codex/registry/product-version-matrix.yaml。
- 交付包编排先读 .codex/registry/delivery-manifest.yaml。
- 组件部署验证先读 .codex/registry/dev-environments.yaml 和 docs/playbooks/DSPM-开发环境.md。
- 产品级 Skill 位于 .agents/skills/。
- 运行时资产位于 .codex/，长期文档位于 docs/。
- 产品级 API 契约与可执行测试资产位于 api-tests/；接口变更先读 api-tests/AGENTS.md。

**组件工作区**

- 本地组件默认 clone 到 components/<组件名>/。
- components/*/ 被产品仓 .gitignore 忽略，避免组件源码误入产品仓提交。
- 从组件目录启动 Codex 时，应先读取产品仓 ../../AGENTS.md、../../docs/README.md、../../.codex/README.md。

**多模块修改**

- 涉及多个模块代码修改时，开启 Subagent，并使用 GPT-5.3-Codex-Spark 执行代码切片。
- 主线程负责需求、边界、验收和最终集成判断；Subagent 只处理明确切片。

**一致性与验证**

- 修改 components/ 或 .agents/skills/ 时，必须同步检查产品文档、组件文档、注释、提测材料和 Skill 说明是否一致。
- 不推荐 TDD；推荐 Bundling Test，以产品能力切片组织集成测试、回归验证和人工验收证据。
- 仅涉及产品主仓的变更不要求先部署到 proda-dev；应完成本仓检查后及时提交并推送。
- 涉及 components/ 的源码修改，提交 Git 前必须先部署到 proda-dev 完成集成测试或人工验证；无法验证时必须记录豁免原因。
- REST API 变更必须先读取 api-tests/AGENTS.md，补齐契约和能力场景后，通过 .codex/scripts/invoke-api-change-gate.ps1 完成部署、接口回归和组件提交；缺少环境时必须关联人工豁免记录。
- 不确定是否影响既有业务、架构或组件运行时，必须提醒人工干预，不由 Agent 自行放行。
- 每个工作日上午 10 点由 Codex 自动化巡检代码、文档、Skill 和验证证据一致性，只输出待人工确认清单，不自动修改、提交或推送。
- Git hooks 只做检查、提醒和高风险阻断；不自动提交、不自动推送、不自动部署。
- 产品主仓自动提交推送必须显式调用 .codex/scripts/publish-product-changes.ps1，当前支持 main 和 release/v1.1.8，不要放入 hooks 或每日巡检自动执行。

**【仓库指南 全文完】**

## 3、组件仓 AGENTS.md

组件仓的 AGENTS.md 不重复产品仓的全部知识，它完成一次受控切换。

它说明组件职责、默认构建方式、组件内提交范围，同时把 Agent 指回产品仓的文档、规范和 Registry。涉及既有业务、接口契约、数据流、部署拓扑、权限模型或跨组件架构时，组件仓不能自己拍板，必须回到产品级规则并记录人工审批。

先在产品仓回答为什么、改哪里、受什么约束，再进入组件仓回答具体怎样实现。不是一次性塞给 Agent 全部上下文，而是让它随着任务位置读到刚好需要的内容。

**【附：仓库指南 全文】**

## 仓库指南

**基本要求**

- 总是使用简体中文沟通。
- 简洁至上，遵守 SOLID 设计原则。
- 本仓库是 DSPM 产品工作区中的组件仓：proda-anomaly。
- 组件职责：proda-anomaly-analysis。
- 组件源码、组件内文档和组件测试在本仓提交；产品文档、产品 Skill、版本矩阵和交付清单回 DSPM 产品仓提交。
- 产品仓及组件仓提交信息必须使用中文 Github Commit 规范，格式如 feat: 完善多数据源切换实现，避免并发切换错误与事务中异常。

**DSPM 产品仓入口**

- 启动 Codex 后，跨组件或产品级任务先读 ../../AGENTS.md。
- 产品文档入口：../../docs/README.md。
- AI Native 研发规范：../../docs/standards/ai-native-development.md。
- 组件 registry：../../.codex/registry/component-registry.yaml。
- 组件规则联动说明：../../docs/playbooks/component-agent-linkage.md。

**Skill 联动**

- 产品级 Skill 通过本仓 .agents/skills/ 下的本地目录联接暴露给 Codex。
- Skill 源目录位于 ../../.agents/skills/。
- 不要复制产品仓 Skill 内容到组件仓；只保留本地链接和 .agents/skills/.gitignore。

**开发与验证**

- 默认构建命令：$BuildCommand。
- 修改既有业务、接口契约、数据流、部署拓扑、权限模型或跨组件架构前，必须先读取产品仓规范并记录人工审批信息。
- 涉及多个模块代码修改时，开启 Subagent，并使用 GPT-5.3-Codex-Spark 执行代码切片。
- 涉及组件源码修改，提交前必须按产品仓规范完成 proda-dev 集成验证或记录人工豁免。

**提交边界**

- 规则联动提交只允许包含 AGENTS.md、.agents/skills/.gitignore 和可选 .codex/dspm-link.yaml。
- 不得把业务源码、target/、日志、临时文件或产品仓 Skill 内容混入规则联动提交。
- 规则联动提交只能通过产品仓显式脚本触发，不放入 hook 或每日巡检自动执行。

**【仓库指南 全文完】**

## 4、AI Native 统一规范

设计面向 Agent 的开发规范，也可以看作是 Agent 的宪法：

![设计 DSPM AI Native 开发规范](./images/ai-native-dev-standards-redacted.png)

它是整个产品仓的工作流定义，在产品仓触发任务时都需要遵守该规范完成，尤其需要保证跨组件以及文件之间的一致性，减少 Agent 上下文污染。

**【附：AI Native 开发工作流规范 全文】**

## AI Native 开发工作流规范

本文定义 DSPM 产品仓、组件仓、Skill、文档和 proda-dev 验证之间的协作规则。

**知识基准**

- docs/ 是产品级长期知识基准。
- components/<组件名>/ 是组件源码、组件文档和真实实现基准。
- .codex/registry/ 是组件、版本、交付和环境的机器可读基准。
- .agents/skills/ 是可复用 Agent 工作流基准。
- 涉及既有业务或架构时，必须先读取上述基准，不允许只凭模型记忆下结论。

**人工审批**

- 修改既有业务规则、接口契约、数据流、部署拓扑、权限模型或跨组件架构前，必须获得人工审批。
- 审批记录至少包含：审批人、审批时间、审批结论、影响范围、关联 Issue 或 MR。
- 当前采用文档化门禁：缺少审批记录时必须在输出中列为风险，但 CI 暂不强制阻断。

**代码与文档一致性**

- 产品主仓内文档、registry、Skill、脚本、模板和 GitLab 编排变更应及时提交并推送到远端，避免长期停留在本地工作区。
- 修改 components/ 时，同步检查对应 docs/components/、docs/architecture/、docs/testing/、registry 和提测材料。
- 修改 .agents/skills/ 时，同步检查 AGENTS.md、.codex/README.md、相关 playbook 和 prompt 是否仍一致。
- 鼓励把稳定业务约束、边界、不变量和容易误用的规则写成代码注释；注释应解释原因，不重复代码表面含义。
- 若代码、文档、Skill 暂时不能同步，必须记录不一致项、影响和补齐计划。
- 不确定变更归属、影响范围或审批要求时，必须列为人工干预项，不由 Agent 自行放行。

**测试策略**

- 不推荐以 TDD 作为默认流程。
- 推荐 Bundling Test：围绕产品能力切片组织一组验证证据，包括组件构建、集成测试、回归检查、人工验收和部署环境验证。
- 单元测试仍可用于复杂算法、边界函数和低成本回归，但不作为所有修改的前置要求。
- 提测材料必须能追溯到组件 commit、部署环境、验证命令和人工验收结论。

**API 交付门禁**

- 本节只适用于 REST API 的 Controller/路由、OpenAPI operationId、请求响应模型、鉴权、错误码及业务可观察行为变更；非 API 后端改动继续使用既有 Bundling Test。
- Codex 必须按“审批 → 补齐 OpenAPI 与能力场景 → 暂存组件变更 → 部署 → 接口回归 → 组件提交 → Bundling Test 记录”的顺序执行。接口变更必须显式提供受影响组件和 operationId。
- 组件提交只能由 .codex/scripts/invoke-api-change-gate.ps1 在静态校验、dspm-dev 部署和关联能力的 Bruno smoke、regression、negative 回归全部成功后执行；该命令一次只处理一个组件。
- 缺少能力引用、Bruno 场景、专用测试账号、数据域或环境变量时，门禁必须停止。只有 docs/approvals/ 中包含审批人、审批时间、审批结论、环境缺失原因、风险和补测计划，并明确批准的豁免记录，才允许跳过真实环境测试提交。
- Schemathesis 只运行 policy.yaml 白名单，保留在定时回归，不作为提交前门禁条件。写场景必须备份、回读并恢复专用数据；恢复失败不得提交。
- 门禁在组件 .git/dspm-api-gate/ 记录提交基线、暂存差异哈希、部署命令、测试报告和结果。该私有凭证不进入 Git；产品仓的 API 资产与 Bundling Test 仍使用显式发布脚本单独提交。

**提交信息规范**

- 产品仓和组件仓统一使用中文 Github Commit 规范。
- 提交信息格式为 <type>: <中文说明>，例如 feat: 完善多数据源切换实现，避免并发切换错误与事务中异常。
- 常用 type 包括 feat、fix、docs、refactor、test、chore、ci、build。
- 规则联动提交推荐使用 chore: 同步 DSPM Agent 规则约束，不得使用纯英文提交说明。

**深模块设计**

- 对外暴露稳定接口、契约和少量高价值入口。
- 将复杂实现、兼容分支、部署细节和环境差异隐藏在模块内部。
- 新增抽象必须减少真实复杂度、降低重复或固化稳定边界；不要为形式化分层而增加间接层。
- 跨组件契约变更必须先记录产品级影响，再进入组件仓实现。
- 复杂功能、重构、架构边界调整或验证质量不确定时，使用 .agents/skills/superpowers-quality-extension 做设计质量、架构边界和验证证据门禁。
- 该 Skill 用于把复杂性预算、深模块、依赖方向、业务规则隔离和 fresh evidence 检查接入 Superpowers 工作流；不得把它降级为泛化代码风格清单。

**proda-dev 验证**

- 仅涉及产品主仓的文档、registry、Skill、脚本或模板变更，不要求部署到 proda-dev 后再提交；完成本仓检查后应及时提交并推送。
- 涉及 components/ 的源码修改，提交 Git 前必须部署到 proda-dev 并完成集成测试或人工验证。
- 默认环境信息见 .codex/registry/dev-environments.yaml。
- 默认操作手册见 docs/playbooks/DSPM-开发环境.md。
- 无法部署或验证时，必须记录豁免原因、风险、后续验证计划和人工确认人。

**每日一致性巡检**

- 工作日上午 10 点由 Codex 自动化检查产品仓和组件仓状态。
- 巡检只读执行，不自动修改、不自动提交、不自动推送、不自动部署。
- 输出必须包含：代码变更、文档变更、Skill 变更、产品仓待提交/待推送项、组件验证证据、不一致项、需要人工确认项。
- 发现产品仓待提交或待推送变更时，可提示人工显式运行 .codex/scripts/publish-product-changes.ps1 -Message "<commit message>"；在 release 分支上可显式增加 -Branch release/vX.Y.Z。

**Hooks 边界**

- Git hooks 可用于自动检查、自动测试和阻断明显错误。
- Git hooks 不自动 git commit、不自动 git push、不自动部署。
- 产品主仓快速提交推送应由显式脚本或人工命令触发，并保留检查结果和人工确认点。

**产品仓自动发布脚本**

- .codex/scripts/publish-product-changes.ps1 仅用于产品主仓资产自动提交推送，当前支持 main 和 release/vX.Y.Z。
- 脚本会运行本仓检查、确认 components/* 被忽略、确认组件仓无本地变更、确认远端没有领先本地。
- 工作区无文件变更时，脚本应正确输出 nothing to do；若本地分支已有未推送 commit，则可以只执行 push。
- -DryRun 会输出目标分支、远端、ahead/behind 和产品仓变更范围；真实执行前应先用 -DryRun 复核提交范围。
- 脚本遇到组件仓变更、远端领先、检查失败或影响范围不明确时必须停止并提示人工干预。
- 脚本不处理组件仓提交，不自动 rebase，不强推；推送目标必须与当前分支一致。

**组件仓启动 Codex**

- proda-api-service、proda-anomaly、proda-risk-calc 通过组件仓 AGENTS.md 固化 DSPM 最小规则。
- 组件仓 AGENTS.md 只保留稳定入口和硬规则；产品文档、registry、Skill 内容仍以产品仓为准。
- 组件仓 .agents/skills/ 下的产品 Skill 必须使用本地目录联接指向 ../../.agents/skills/，不要复制 Skill 内容。
- 产品仓 Skill 或文档内容更新时，不需要提交组件仓；组件会通过链接和相对路径读取最新内容。
- 产品仓新增/删除必须暴露给组件的 Skill，或修改组件启动硬规则时，显式运行 .codex/scripts/sync-component-agent-assets.ps1 并按需执行 .codex/scripts/publish-component-agent-config.ps1。
- 规则联动提交不得包含业务源码、target/、日志、临时文件或既有未完成变更。

**【AI Native 开发工作流规范 全文完】**

## 5、知识一致性巡检

任务并发执行难免会出现知识冲突，设计一致性巡检既是对知识库的保护，也是对 Agent 上下文的保护。借助 Codex 的定时任务完成每日知识一致性巡检。

DSPM 将定时巡检设计成只读动作：检查代码、文档、Skill 和验证材料是否一致，只输出待人工确认项，不自动修改、不自动提交，实现资产清点。

![DSPM AI Native 每日一致性只读巡检结果](./images/daily-consistency-check-redacted.png)

巡检意义的背后，还是培养团队构建知识循环的契约。比如刚开发了新菜单，就可以将菜单纳入操作手册，作为基础事实知识库的一部分，为后续开发菜单添加 Skill、开发环境菜单更新、菜单结构错误排查等留下可追溯的证据：

**【附：DSPM 菜单配置 全文】**

## DSPM 菜单配置

本文沉淀 DSPM/产品A菜单加载、权限过滤、接口鉴权和新增菜单的标准流程。运行时以 core-webapi 的 /proda-base/api/sys/menus 为入口。

**加载链路**

菜单接口的核心链路是：

```text
app_sys_application
  -> app_sys_menus
  -> app_sys_role_function
  -> app_sys_route_interface
  -> app_sys_user.default_router_*
  -> frontend config.js / route registry
```

app_sys_application 决定顶部应用列表。core-webapi 会读取 type='application'、is_active=1、app_desc 不为空的应用，返回到菜单接口的 content.application。code='base'、type='default' 是默认系统应用，不应当被当成业务应用下拉项。

app_sys_menus 决定菜单树和前端路由。application 必须匹配已启用应用，根节点通常 parent_name is null，子节点通过 parent_name = menu_code 组织。status='1' 才参与后端菜单构建；hidden='1' 仍可作为隐藏路由返回给前端，但不作为可见菜单展示。

app_sys_role_function 决定用户是否能看到或访问某个功能。菜单 menu_code 必须出现在用户角色的 function_id 集合中，或者菜单自身 manage_free='1'，否则后端会过滤掉该菜单。只写 app_sys_menus 不补角色权限，菜单通常不会出现在接口响应里。

app_sys_route_interface 决定 routeCode 到接口 URL 的后端鉴权映射。前端请求业务接口时会携带 routeCode；如果 URL 已在该表配置，后端会要求 routeCode 匹配。页面能打开但接口返回无权限、404 或被拦截时，要优先检查这里。

app_sys_user.default_router_id 和 default_router_name 决定用户登录后的默认落点。默认路由必须存在、启用、用户有权限、前端已注册，否则登录后可能落到空页面或异常页。

前端 base_web/config.js 中的 MF_CONFIG.services 决定可加载的微前端服务。数据库启用了应用并不代表前端能加载对应模块；新增业务应用或恢复全量应用时，必须同时确认 service 配置和前端路由注册。

**菜单类型**

- 类型：顶部业务应用；关键字段：app_sys_application.type='application'；说明：控制应用下拉和应用过滤范围
- 类型：默认系统应用；关键字段：app_sys_application.type='default'、code='base'；说明：承载系统管理等默认菜单
- 类型：可见菜单；关键字段：app_sys_menus.status='1'、hidden='0'；说明：用户可在菜单栏看到
- 类型：隐藏路由；关键字段：app_sys_menus.status='1'、hidden='1'；说明：详情、编辑、新建等页面路由
- 类型：按钮/功能权限；关键字段：app_sys_role_function.function_id；说明：可不直接对应可见菜单，但仍参与权限判断
- 类型：接口鉴权；关键字段：app_sys_route_interface.route_code/url；说明：routeCode 与后端接口 URL 的授权关系

**新增菜单流程**

1. 确认归属。

- 产品A页面通常 application='proda'。
- 系统菜单通常 application='base'。
- 新业务应用要先确认 app_sys_application 和前端 MF_CONFIG.services。

2. 参考同类菜单。

- 查询同父级、同应用、同页面类型的菜单行。
- 复用已有字段约定，例如 menu_type、menu_property、level1、menu_category、new_open_window。

3. 写入或更新 app_sys_menus。

- menu_code 必须唯一且与前端 routeCode/route name 对齐。
- 设置 menu_name、parent_name、menu_level、menu_order。
- 可见菜单设置 status='1'、hidden='0'。
- 新建、编辑、详情页设置为 hidden route：status='1'、hidden='1'。

4. 补角色权限。

- 给目标角色插入或更新 app_sys_role_function。
- admin_user 验收时至少要有 function_id=<menu_code> 且 value 非零。
- 父级菜单缺权限时，子菜单即使有权限也可能无法到达。

5. 补接口鉴权。

- 页面调用接口时，为页面 routeCode 插入对应 URL。
- 一个页面经常需要多条接口 URL。
- hidden route 同样要配置 route-interface，否则页面打开后接口会被拦截。

6. 核对前端。

- 确认 menu_code 能匹配前端 route name 或页面注册。
- 跨应用菜单要确认 base_web/config.js 中存在对应 MF_CONFIG.services。
- 只改数据库不能补齐不存在的前端页面。

7. 必要时更新默认路由。

- 只有当新增菜单要成为登录落点时，才更新 app_sys_user.default_router_id/default_router_name。
- 默认路由必须是用户可访问且前端可渲染的 route。

8. 刷新和验收。

- 重新登录以刷新用户菜单和权限缓存。
- route-interface 由 core-webapi 缓存，必要时重启 core-webapi 或等待缓存刷新周期。

**验收命令**

检查菜单是否存在：

```sql
select id, menu_code, menu_name, parent_name, application, status, hidden, menu_order
from app_sys_menus
where menu_code in ('<menu-code>', '<parent-code>')
order by application, menu_level, menu_order;
```

检查 admin_user 权限：

```sql
select f.*
from app_sys_user u
join app_sys_user_role ur on ur.user_id = u.user_id
join app_sys_role_function f on f.role_id = ur.role_id
where u.user_name = 'admin_user'
  and ifnull(u.del_flag, '0') = '0'
  and f.function_id in ('<menu-code>', '<parent-code>');
```

检查接口鉴权：

```sql
select route_code, url
from app_sys_route_interface
where route_code = '<menu-code>'
order by url;
```

检查默认路由：

```sql
select user_name, default_router_id, default_router_name
from app_sys_user
where user_name = 'admin_user';
```

运行时菜单接口验收：

```powershell
$token = "<authToken>"
curl.exe --noproxy "*" -H "authToken: $token" http://192.168.x.10:19418/proda-base/api/sys/menus
```

**常见故障**

菜单表有记录但不显示：

- app_sys_application 未启用对应应用。
- app_sys_menus.status 不是 1。
- 父级菜单缺失、禁用或隐藏关系不符合预期。
- 用户角色缺少 app_sys_role_function。
- 前端当前应用范围不包含该 application。

页面能打开但接口失败：

- 前端请求的 routeCode 与 app_sys_route_interface.route_code 不一致。
- URL 已配置到其他 routeCode，当前 routeCode 无授权。
- hidden route 缺少接口映射。
- 后端接口路径实际由其他 Nginx 路由或服务提供。

登录后默认页异常：

- app_sys_user.default_router_id 指向不存在或禁用菜单。
- 默认路由对应菜单无角色权限。
- 前端没有注册该 route。
- 当前应用范围隐藏了默认路由所属应用。

应用下拉有应用但点击失败：

- app_sys_application 已启用，但 base_web/config.js 缺少对应 MF_CONFIG.services。
- 微前端静态目录或 Nginx route 不存在。
- 前端包版本与菜单 code 不匹配。

系统菜单缺失：

- 默认系统应用不是 code='base'、type='default'。
- application='base' 的系统菜单缺角色权限。
- 父级 system 或中间层菜单缺失、禁用或被错误隐藏。

**修复案例：四类菜单 SQL + 前端包**

19418 菜单错误最终通过四类菜单 SQL 和匹配的前端包一起修复。仓库内基线资产位于：

```text
.codex/menu-baselines/187-menu-fix-19418/
```

该目录包含：

- 文件：app_sys_application.sql；表：app_sys_application；作用：顶部应用范围和启用状态；建议顺序：1
- 文件：app_sys_menus.sql；表：app_sys_menus；作用：菜单树、可见菜单、隐藏路由和排序；建议顺序：2
- 文件：app_sys_role_function.sql；表：app_sys_role_function；作用：角色菜单权限和功能权限；建议顺序：3
- 文件：app_sys_route_interface.sql；表：app_sys_route_interface；作用：routeCode 到后端接口 URL 的鉴权映射；建议顺序：4

这四类 SQL 是菜单数据闭环，但不是完整运行闭环。前端包必须同时匹配：

- 菜单 menu_code 要能对应前端 route name 或页面注册。
- 业务应用要有对应微前端 service 和静态资源。
- hidden route 的新建、编辑、详情页也必须在前端包中存在。
- 数据库启用应用但前端包缺少模块时，菜单接口正常也会点击失败。

app_sys_user.default_router_id 和 default_router_name 是登录落点检查项，不属于四类菜单 SQL。只有登录默认页异常，或新增菜单要成为默认页时，才单独更新并验收默认路由。

应用该基线前必须先完成目标环境备份和磁盘空间检查。应用后至少验收：

```sql
select count(*) from app_sys_application;
select count(*) from app_sys_menus;
select count(*) from app_sys_role_function;
select count(*) from app_sys_route_interface;
```

并重新登录调用菜单接口确认应用下拉、可见菜单、隐藏路由跳转和接口 routeCode 鉴权都正常。

**迁移注意**

DataGrip MCP 只用于小规模只读核验和差异查询，不用于全量菜单导出。全量跨库迁移应使用数据库原生导出/导入，并提前确认：

- 源库和目标库方向。
- 目标端完整备份。
- 远端磁盘空间。
- 事务和回滚脚本。
- 运行时登录、菜单接口和 route-interface 缓存刷新。

**【DSPM 菜单配置 全文完】**

再比如产品固定选型的 ORM 框架 MyBatis 的使用规范：针对 Codex 自行生成注解式 Mapper、没有在正确分层处理数据源切换等问题，及时完善 MyBatis Mapper 代码规范：

**【附：产品A MyBatis 代码生成与重构规范（强制版） 全文】**

## 产品A MyBatis 代码生成与重构规范（强制版）

**1. 适用范围**

- 适用于 proda-api-service、proda-risk-calc、proda-anomaly-analyze 三个项目。
- 适用于新增功能、缺陷修复、性能优化、代码生成与重构场景。
- 本规范为强制规范（MUST）。未满足条目需在 PR 中明确说明例外原因和风险。

**2. 总体原则**

- 数据访问遵循分层：controller/task/runner/manager -> service -> repository -> mapper，禁止跨层直接访问 SQL。
- MyBatis-Plus 作为默认数据访问方式，优先用于单表 CRUD、简单条件查询和标准分页。
- Mapper 只负责 SQL 与映射（BaseMapper/XML/resultMap/SQL 片段），不得承载业务流程与事务语义。
- Repository 负责数据访问策略（分页、shape 路由、list+count、exists、join 优化），屏蔽 Mapper 细节。
- Service 负责业务用例与事务（校验、编排、跨资源调用），不得直接拼接复杂 SQL。
- 数据库访问需要先指明数据源或切换数据源，在 Service 或 Repository 完成。
- QueryWrapper/UpdateWrapper 仅允许出现在 Repository 或 Service 内部，不得出现在 Controller/Task/Runner/Manager。
- 复杂查询必须下沉到 Mapper.xml，不得在 Service 层拼接复杂 SQL。
- 同一功能的 SQL 逻辑只保留一个事实来源，避免“注解 SQL + XML SQL”并存分叉。

**3. 代码生成规范（MUST）**

**3.1 生成策略**

- 默认生成 Entity、Mapper、Repository、Service、ServiceImpl、DTO/VO（按项目需要）并遵循现有包结构。
- 单表 CRUD 统一使用 MyBatis-Plus BaseMapper 与 Wrapper。
- 复杂统计、聚合、多表关联、窗口函数查询统一使用 XML SQL。

**3.2 命名与契约**

- Mapper 方法命名统一：selectBy...、listBy...、pageBy...、insert...、update...、delete...。
- Repository 方法命名统一：find...、list...、page...、exists...、count...，体现“查询语义”而非 SQL 细节。
- Mapper 入参与返回值使用明确类型，禁止用 Map<String, Object> 作为通用输入输出（报表类例外需说明）。
- 分页接口必须包含稳定排序字段，且有默认排序策略。

**3.3 Repository 与 Service 边界**

- Repository 禁止包含业务规则判断、跨资源流程编排、事务注解。
- Service 禁止直接依赖 Mapper（历史存量逐步治理），新增代码必须通过 Repository 访问数据。
- Controller/Task/Runner/Manager 禁止直接注入 Mapper，新增代码必须通过 Service 调用。

**3.4 XML 与接口一致性**

- XML namespace 必须与 Mapper 接口全限定名一致。
- XML id 必须与 Mapper 方法名一致。
- resultMap、parameterType、返回类型与接口声明保持一致。
- 重命名方法或改参数时，必须同步更新 XML 与全部调用点。

**4. SQL 编写规范（MUST）**

- 禁止 SELECT *，必须显式列出字段。
- 禁止字符串拼接 SQL，统一使用参数绑定。
- 动态 SQL 必须使用 <where>、<set>、<trim>、<foreach> 等标准标签，避免空条件或尾逗号。
- IN、LIKE、ORDER BY 的动态输入必须有白名单或参数校验。
- 批量查询和批量写入必须设置合理批次上限，避免一次性超大 SQL。

**5. 多数据源与事务边界（MUST）**

- MySQL 与 ClickHouse 的 Mapper 必须逻辑隔离（包路径、命名或模块边界清晰可辨）。
- @Transactional 仅用于 MySQL OLTP 事务逻辑。
- 禁止在同一个 @Transactional 方法中混用 MySQL 与 ClickHouse 读写。
- 跨库一致性采用“MySQL 事务提交后异步事件/补偿重试”模式，不采用分布式事务作为默认方案。
- ClickHouse 查询必须带时间范围或分区条件，避免无界扫描。

**6. 重构规范（MUST）**

**6.1 重构前**

- 标记高风险 SQL（核心报表、调度任务、关键路径 API）。
- 记录原始行为基线：返回结果、耗时、主要 SQL 执行计划（至少关键查询）。

**6.2 重构中**

- 仅在一处维护最终 SQL，删除废弃 SQL 与无用 Mapper 方法。
- 对高频查询验证索引命中（MySQL 使用 EXPLAIN）。
- 变更字段语义或返回结构时，同步更新 DTO/VO、调用方和接口文档。

**6.3 重构后**

- 执行回归测试，覆盖 Service/Mapper 交互和调度任务路径。
- 对比关键查询性能，不得出现明显退化（如全表扫描替代索引扫描）。

**7. 测试与验收场景（MUST）**

- 单表 CRUD：新增、更新、删除、分页、空参数、边界参数。
- 动态 SQL：空集合、null 参数、组合条件。
- 复杂查询：典型输入、极端输入、无数据输入。
- 多数据源：事务方法不触发 ClickHouse Mapper；ClickHouse 查询有边界条件。
- 兼容性：重构前后关键接口结果一致（允许的字段变更需在 PR 明示）。

**8. PR 自检清单**

- [ ] 单表 CRUD 优先使用 MyBatis-Plus，复杂 SQL 已下沉 XML
- [ ] 新增代码满足 Service -> Repository -> Mapper 分层，未出现上层直连 Mapper
- [ ] QueryWrapper/UpdateWrapper 未出现在 Controller/Task/Runner/Manager
- [ ] 本次变更未出现 SELECT *
- [ ] 动态 SQL 未使用字符串拼接，均为参数绑定
- [ ] XML 与 Mapper 方法签名一致（namespace/id/入参/出参）
- [ ] 未在同一事务方法中混用 MySQL 与 ClickHouse
- [ ] 关键 SQL 已完成执行计划或性能基线核对
- [ ] 已补充或更新必要的 Service/Mapper 回归测试
- [ ] 已删除废弃 Mapper 方法、无用 SQL、未使用导入与死代码

**【产品A MyBatis 代码生成与重构规范（强制版） 全文完】**

## 6、端到端交付

最后，验证端到端交付能力。

那些反复说明的规范、重复交代的环境配置、可重用的开发流程等，在 AI Native 工作流的驱动下变成了更自动、更稳定的工程资产，串联起**当前产品或项目上下文**下从需求分析、任务拆解、编码测试、部署、自动或人工验证，到代码与分支合并的完整流程。

![告警 FTP 推送跨主机验证方案的实现结果](./images/alarm-ftp-verification-redacted.png)

这里展示的是生成代码后自动打包部署到开发环境的过程。由于生成 Plan 前的多轮会话已经补充确认了验收条件，因此 Codex 一并构造了用于 FTP、FTPS、SFTP 等测试的 Docker 镜像，仿照 Testcontainers 的验证思路，尽可能真实地模拟了 FTP 登录连接与文件上传，并将测试服务构建脚本连同测试方法说明沉淀到产品仓，比如按照 API 验收的 Bundling Test：

**【附：告警 FTP 推送测试方法 全文】**

## 告警 FTP 推送测试方法

**1. 测试目标**

本文说明告警 FTP 推送功能的验证方法，以及产品仓中基于 Docker 构建的 FTP/SFTP/隐式 FTPS 模拟服务。

验证目标包括：

- FTP/SFTP/隐式 FTPS 登录联通。
- 异常、威胁告警真实上传 CSV。
- 远端目录不存在时不创建目录、不上传文件，并记录失败原因。
- FTP 推送失败不影响其他告警推送方式。
- 非异常/威胁告警对象传入 openFtp=true 时，保存结果自动改为 false。
- IPv4 必须完整通过；IPv6 依赖环境网络可达性。

**2. 被测链路**

告警 FTP 推送涉及两个组件：

- 组件：proda-api-service；职责：保存告警 FTP 配置、模板、详情脱敏、非异常/威胁自动关闭 openFtp，并代理 FTP 联通测试
- 组件：proda-anomaly；职责：执行 FTP/SFTP/隐式 FTPS 登录测试、CSV 生成、目录校验、上传和失败隔离

开发环境默认链路：

- 服务：前端/API 代理；地址：http://192.168.x.10:19418/api
- 服务：proda-api-service；地址：proda-dev:18180
- 服务：proda-anomaly；地址：proda-dev:18182
- 服务：FTP Docker 主机；地址：192.168.x.20

**3. Docker 模拟服务说明**

测试服务位于：

```text
tools/alarm-output-test-services/
```

该目录提供一组 Docker Compose 服务，用于模拟告警推送的远端文件服务器。

服务类型：

- 服务：ftp-ipv4 / ftp-ipv6；协议：FTP；说明：基于 vsftpd，使用被动模式
- 服务：sftp-ipv4 / sftp-ipv6；协议：SFTP；说明：基于 OpenSSH SFTP
- 服务：ftps-ipv4 / ftps-ipv6；协议：隐式 FTPS；说明：基于 Python 标准库实现最小隐式 FTPS 服务，使用 TLS 加密控制通道和数据通道

统一账号：

- 项：用户名；值：proda
- 项：密码；值：******
- 项：存在目录；值：/upload/exist
- 项：缺失目录；值：/upload/missing

说明：表中的密码是 Docker 模拟服务的真实登录密码（发布版已隐去）。调用产品A接口时，ftpPassword 不传明文，必须传前端按产品A既有 DES/AES 方式加密后的密文；编辑已有规则或模板且未修改密码时，可传空或 ******，由 proda-anomaly 根据 sourceType/sourceId 读取已保存密文并解密测试。

IPv4 端口：

- 协议：FTP；控制端口：21021；被动端口：21100-21109
- 协议：SFTP；控制端口：21022；被动端口：无
- 协议：隐式 FTPS；控制端口：21990；被动端口：21900-21909

IPv6 端口：

- 协议：FTP；控制端口：22021；被动端口：22100-22109
- 协议：SFTP；控制端口：22022；被动端口：无
- 协议：隐式 FTPS；控制端口：22990；被动端口：22900-22909

远端模式下，FTP/FTPS IPv4 被动地址通过 PASV_ADDRESS=192.168.x.20 固定，避免服务端返回 Docker 容器内地址。

**4. 启动测试服务**

远端 Docker 主机：

```text
root@192.168.x.20
```

启动命令：

```powershell
.\.codex\scripts\manage-alarm-ftp-test-services.ps1 `
  -Mode Start `
  -Remote `
  -SshHost root@192.168.x.20 `
  -CleanData
```

检查服务状态：

```powershell
.\.codex\checks\check-alarm-ftp-test-services.ps1 `
  -Remote `
  -SshHost root@192.168.x.20 `
  -FtpIpv4Host 192.168.x.20
```

联通与上传检查脚本默认使用 FtpPasswordCipher 中的测试密文作为产品A接口入参。若测试服务密码调整，需要先按产品A既有加密方式生成新密文，再通过参数覆盖：

```powershell
.\.codex\checks\check-alarm-ftp-test-services.ps1 `
  -Remote `
  -SshHost root@192.168.x.20 `
  -FtpIpv4Host 192.168.x.20 `
  -FtpPasswordCipher "<PRODA_DES_CIPHER>"
```

说明：

- 不要把 Docker 主机 root 密码写入仓库、脚本或文档。
- 建议使用交互式 SSH、临时 SSH key 或本机 SSH alias。
- -CleanData 会清理模拟服务挂载目录，适合重新开始一轮验收。

**5. IPv6 可达性检查**

先在 Docker 主机获取全局 IPv6：

```powershell
ssh root@192.168.x.20 "ip -6 addr show scope global"
```

再从 proda-dev 验证 IPv6 端口可达。

如果 Docker 主机没有可从 proda-dev 访问的全局 IPv6，IPv6 用例记录为环境阻塞，不判定为功能失败。

**6. 联通测试**

通过 proda-api-service 代理接口验证登录：

```http
POST http://192.168.x.10:19418/api/insight/alarm/output/ftp/test
Content-Type: application/json
```

FTP 示例：

```json
{
  "ftpProtocol": "FTP",
  "ftpHost": "192.168.x.20",
  "ftpPort": 21021,
  "ftpUsername": "proda",
  "ftpPassword": "ENCRYPTED_BY_PRODA_DES"
}
```

SFTP 示例：

```json
{
  "ftpProtocol": "SFTP",
  "ftpHost": "192.168.x.20",
  "ftpPort": 21022,
  "ftpUsername": "proda",
  "ftpPassword": "ENCRYPTED_BY_PRODA_DES"
}
```

隐式 FTPS 示例：

```json
{
  "ftpProtocol": "FTPS",
  "ftpHost": "192.168.x.20",
  "ftpPort": 21990,
  "ftpUsername": "proda",
  "ftpPassword": "ENCRYPTED_BY_PRODA_DES"
}
```

编辑已有告警规则且未修改密码时，可以使用已保存规则的密文：

```json
{
  "sourceType": "alarmRule",
  "sourceId": 1001,
  "ftpProtocol": "FTP",
  "ftpHost": "192.168.x.20",
  "ftpPort": 21021,
  "ftpUsername": "proda",
  "ftpPassword": "******"
}
```

编辑已有 FTP 模板且未修改密码时，可以使用已保存模板的密文：

```json
{
  "sourceType": "template",
  "sourceId": 3,
  "ftpProtocol": "SFTP",
  "ftpHost": "192.168.x.20",
  "ftpPort": 21022,
  "ftpUsername": "proda",
  "ftpPassword": "******"
}
```

成功响应：

```json
{
  "status": "success",
  "content": true,
  "message": "测试通过",
  "errorCode": ""
}
```

**7. 上传测试**

真实上传建议直接调用 proda-anomaly 执行动作接口：

```http
POST http://192.168.x.10:18182/api/insight/alarm/output/do
Content-Type: application/json
```

测试字段建议固定为：

```text
uuid,name,riskScore,foundTime,modelName,summary
```

上传目录使用：

```text
/upload/exist
```

预期结果：

- FTP/SFTP/隐式 FTPS 均能上传 CSV。
- 异常文件名格式：alarm_ftp_anomaly_yyyyMMddHHmmss.csv。
- 威胁文件名格式：alarm_ftp_threat_yyyyMMddHHmmss.csv。
- CSV 使用 UTF-8。
- CSV 包含表头。
- 字段顺序与 ftpCsvFields 一致。
- 内容包含本次测试 UUID 或 marker。

上传后可在 Docker 主机挂载目录检查文件：

```text
/tmp/dspm-alarm-output-test-services/data/ftp-ipv4/upload/exist
/tmp/dspm-alarm-output-test-services/data/sftp-ipv4/upload/exist
/tmp/dspm-alarm-output-test-services/data/ftps-ipv4/upload/exist
```

**8. 缺失目录测试**

将上传目录改为：

```text
/upload/missing
```

预期结果：

- 不创建 /upload/missing。
- 不上传 CSV。
- proda-anomaly 日志记录：

```text
目录路径不存在: /upload/missing
```

告警输出接口仍可返回整体成功，因为单个推送动作失败不应影响其他推送方式继续执行。

**9. 非异常/威胁对象校验**

保存非异常、非威胁告警规则时，如果请求中传入：

```json
{
  "openFtp": true
}
```

后端应自动保存为：

```json
{
  "openFtp": false
}
```

数据库验证点：

```sql
SELECT b.id,
       b.alarm_name,
       b.alarm_object,
       a.open_ftp,
       a.ftp_protocol,
       a.ftp_host,
       a.ftp_port,
       a.ftp_directory,
       a.ftp_csv_field
FROM insight_alarm_base b
LEFT JOIN insight_alarm_action a ON a.alarm_id = b.id
WHERE b.alarm_name = '<测试规则名称>';
```

预期：

- alarm_object 不是 anomaly 或 threat。
- open_ftp = 0。
- FTP 配置字段为 NULL。
- 其他推送配置不丢失。

**10. 常见问题**

**10.1 FTP 登录成功但上传失败**

优先检查：

- FTP/FTPS 被动端口是否开放。
- FTP/FTPS 服务端返回的被动地址是否为 Docker 宿主机地址。
- PASV_ADDRESS 是否设置为 192.168.x.20。
- /upload/exist 是否存在。

**10.2 FTPS 联通失败**

优先确认：

- 使用的是隐式 FTPS，不是显式 FTPS。
- 端口为 21990。
- 服务端容器 ftps-ipv4 处于 Up 状态。
- 客户端支持自签证书信任或跳过证书校验。

**10.3 IPv6 失败**

IPv6 依赖三件事同时满足：

- Docker 主机有全局 IPv6。
- Docker daemon 能发布 IPv6 端口。
- proda-dev 到该 IPv6 路由可达。

任一条件不满足时，IPv6 用例记录为环境阻塞。

**10.4 接口返回成功但文件没出现**

告警推送采用失败隔离，接口整体成功不代表每个动作都成功。

需要同时检查：

- Docker 主机挂载目录。
- proda-anomaly 日志。
- 是否写到了 /upload/exist 对应服务目录。
- ftpProtocol、ftpHost、ftpPort 是否与目标服务匹配。

**【告警 FTP 推送测试方法 全文完】**

这套改造的思路就是围绕知识基准展开：先让知识可读取、事实可校验、结果可证明，再扩大自动化范围，重复执行加速知识循环，最终提高开发效率。

未完，见下篇。
