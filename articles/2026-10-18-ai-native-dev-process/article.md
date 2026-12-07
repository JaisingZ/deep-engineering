---
title: AI Native 软件开发流程的演进——知识工程视角下的软件工程
subtitle: 从知识工程的视角重新看软件工程
date: 2026-10-18
tags:
  - 软件工程
  - 知识工程
  - AI Native
---

# 一、Coding Agent 与软件工程

软件开发正在经历一个明显变化：LLM 从回答问题、生成局部代码，逐步进入能够调用工具、读取仓库并执行多步任务的 Agent 形态。从 2025 年 2 月开始，软件世界似乎被不断加速，相信大家对大模型在编程领域的体感尤为明显，一个大致的时间线是：

- Claude 3.7 发布后（2025 年 2 月），具备了生成生产级软件代码的能力
- Claude 4.6 和 GPT-5.4 发布后（2026 年 2 月），具备了接管软件生产流程的能力

另一方面，新闻媒体的宣传也在制造噱头：SaaS 已死、前端已死的言论甚嚣尘上，一人部门、超级个体的故事每天都在上演。

肉眼可见的技术革命发生在眼前，但真正能否改变组织与个体的实践却有天壤之别——需求谁来确认？环境谁来验证？出了问题谁来承担后果？

> Kent Beck 说，在这个时代，他这个骨灰级程序员 99% 的技能都不再有用，但有 1% 技能的价值却被放大了一千倍。
>
> Dario Amodei 说，软件工程 6 个月后将被完全自动化。
>
> Grady Booch 说，这是继算法抽象、面向对象之后的第三个软件黄金时代。

**代码生成变快没有消除交付摩擦，因为瓶颈在知识；当软件工程被看作知识工程后，开发环境需要围绕事实、工序与治理重新设计。**

今天，我们就聚焦在影响千万软件从业者的 Coding Agent 领域，以 Codex 为例结合一项古早的软件工程技艺审视并重构软件开发流程，并接入已有产品与项目中，在实践中检验效果如何。

## 1、Coding Agent 进化史

什么是 Coding Agent？从应用视角回看，Coding Agent 的进化大概是这样的：

- 第一阶段是 Chat
- 在开发流程之外，像一个**外部顾问**——问题复制给它，它给出解释、示例代码、排查建议
- 这个阶段的价值很直接，但问题也明显：上下文全靠人工搬运，AI 不知道你的真实项目结构，不知道环境状态，也不能直接验证结果
- 典型产品如网页版的 ChatGPT
- 第二阶段是 Code Generation
- 进入 IDE，像一个**编码助手**——能理解当前文件、相邻文件，能生成函数、测试、SQL，能执行简单指令
- 这一步让手敲代码的比例下降了，但仍然有瓶颈，那就是很难知道该改哪个组件、哪个分支，也不天然知道编译通过之后还要做什么
- 典型产品如各类 IDE 插件
- 第三阶段是 Workflow Takeover
- 接管工作流程，具备**端到端交付能力**，传统开发流程被解构，需要重新为它设计新的工作流程
- 开发流程被拆开以后，哪些知识可以给它读、哪些动作可以让它做、哪些地方必须由人做判断，开始被重新设计；软件交付效率与质量取决于对 Coding Agent 的驾驭能力，软件工程师工作在比编码更高的一层
- 典型产品如 Cursor、Claude Code、Codex
- 第四阶段是 Automatic Agent
- 可以在长链路上自主规划与执行，实现全自动驾驶

作为核心引擎的大模型越来越强，作为驾驭工具的 Coding Agent 也越来越强。从 Chat 到 Workflow，软件工程师的职责发生了改变：人定义目标、边界、工序和验收标准，AI 负责在这些约束下推进流程，并把结果反馈给人判断：

- 过去，工程师直接控制每一行代码，控制每一个部署环境脚本，控制接口文档的每次更新
- 现在，工程师开始控制安全边界、上下文传递、测试工序和验收目标，控制软件生成流水线

所以，**决定提效的不是模型能不能写出一段代码，而是它能不能在一个正确的流程里，稳定地推进一段工作。**

## 2、软件工程中的摩擦力

人月神话依然奏效。

软件工程的复杂度不仅仅在编码本身，而在于横亘在**意图与实现之间的鸿沟**。仅仅提升编码效率（最多 10%）并不能显著提升软件研发效率。

- **代码生成与审核的摩擦**
- 只要还有需要人工干预的地方，代码生成最后的瓶颈都在人工审核，生成速度越快，**审核**要求越高
- AI 可以很快生成代码，但生成结果并不天然可信——一个**看似简单**的接口字段改动可能牵涉接口兼容、权限逻辑、数据库表结构、缓存、部署脚本、前后端联调、历史数据兼容等一系列问题
- **隐性需求的考验**
- 很多需求（比如说一句话需求）没有异常场景，没有权限边界，没有说明和已有业务的关系，它们大量依赖工程师的**经验**、默契和反复沟通补齐。AI 没有这些隐式背景时，会把模糊需求快速翻译成模糊实现，结果不是提效，而是返工
- 很多协作没有产生 1+1>2 的效果：踩过的坑重复踩，沉淀下来的经验找不到，想复用经验又各种不适配，大量的**知识**靠口口相传。对 AI 也是如此，仿佛每次对话面对的都是一个新来的实习生
- **工作流程割裂**
- 需求和问题来自不同系统，代码在 Git，接口在 Apifox，设计在 Wiki，测试环境配置散落在服务器上，每个系统都有自己的上下文和权限边界
- 人工不断在系统之间复制、解释、确认，知识难以**共享**，AI 的上下文也容易被污染

所以，**如果将软件工程看作知识工程，研发效率的真正瓶颈，不是代码输入速度，而是知识获取、传递、应用与验证的速度。**

# 二、软件工程与知识工程

## 1、全栈的边界

AI 让“全栈工程师”这个古老的名词又复活了。这里说的全栈，不只是前端、后端技术栈，也包括从需求到上线的一段交付责任。

全栈诞生的背景是代码集体所有与端到端交付。

问题是，历史上的全栈并没有产生**协同效应**：

- 几乎没有人可以拥有整套系统/产品的源码，认知负载亦有上限
- 大型软件的维护不只是技术问题，更是工程问题
- 技术栈相似，不等于协作关系就会变好

微服务把业务能力和用户旅程通过 API 分开，所以后端工程师能够**独立交付 API 是有价值的**。同样，Agent 也不是因为看到了更多代码仓库就变成了全栈；它必须在一个明确上下文内工作，才能把局部能力连成稳定交付。

所以，全栈更准确的说法应该带一个限定词：**在一定上下文内的端到端交付**。没有上下文，所谓全栈只是扩大了风险面；有了上下文，协作才能真正加速软件开发。

## 2、做工程 vs. 做技术

架构价值 vs. 行为价值，这也是一个老生常谈的问题：

- 行为价值，是业务方最关心的软件功能
- 架构价值，是业务方不容易看到的软件灵活性

软件易于正常工作更重要，还是软件易于修改更重要？如果软件现在能正常工作，但难以修改，那么需求一变，它就无法继续正常工作；如果软件易于修改，即便出现 bug，也能够更快地恢复。

AI 出现以后，这个区别更明显。生成一段能运行的代码越来越容易，维护它、验证它、让团队敢于继续修改它，反而变得更重要。

所以工程能力不是会多少或多深的技术，而是**在团队协作（AI 与人）环境下，长期稳定输出、持续提高交付水平的能力**。它包括：有风险及时举手，维护架构愿景，不让自己成为单点阻塞，更不让 Agent 把团队带进一个看似当下很快、实际上不可维护的方向。

## 3、软件工程的本质是知识工程

既然编码不是软件中最重要的组成，什么才是呢？

**软件工程的本质是知识工程**：

- 软件只是知识的可执行形式，软件背后的知识才是最重要的：经过提炼的知识，变成这种软件可以帮助客户成功，变成那种软件也可以帮助客户成功
- 知识工程涵盖需求分析、业务建模、编码测试、上线运营的全生命周期：业务知识决定为什么做，架构知识决定系统长什么样，工程知识决定怎样构建、测试、部署和恢复，验收知识决定什么算完成
- 编码只是知识传递过程中不得不采用的一种手段，只传递代码很难有效协作，因此才需要对代码做逆向分析建立业务模型、构建各种说明文档解释代码工作原理、维护各种测试解释代码的行为
- 编码过程真正困难的部分，往往不是遇到某个技术难题，而是不断探索需求、架构、测试和运行环境背后的知识
- 软件开发团队的工作本质是加快知识的循环，团队价值取决于知识的消费而不是知识的生产：没有被消费的知识是没有价值的，没有被加速的知识是低效的

## 4、Human in the Loop

产品开发由多个不同时间尺度、不同控制对象的反馈回路共同驱动。Agentic Coding Loop 控制实现是否符合规格，Developer Feedback Loop 控制规格是否表达了真实意图，External Feedback Loop 控制产品方向是否成立。

Agentic Coding Loop 从小时缩短到分钟以后，系统瓶颈会自然向外移动：代码生成不再是瓶颈，软件质量成为瓶颈，产品判断成为瓶颈，真实反馈速度成为瓶颈。知识工程负责让三个循环之间能够传递事实、判断和证据。

只要人手里还有 AI 不知道的上下文，人就必须在这个 Loop 中，把关键信息持续注入进来。Developer Feedback Loop 很难完全自动化，ROI 衡量、风险承担、责任归属都需要人来把控。

![产品开发的三个关键反馈回路：Agentic Coding Loop（分钟级）、Developer Feedback Loop（小时级）、External Feedback Loop（天级）](./images/three-feedback-loops.jpg)

## 5、Cynefin：先定位认知模式，再选择人机协作方式

Human in the Loop 到底该放在哪里？不能只凭感觉。Cynefin 提供了一个框架：先判断人在当前问题下属于什么认知模式，再决定人和 LLM 怎样协作。

- 清晰（Obvious）
- **问题有明确规则、固定输入和可预期输出**，比如检出代码分支、执行打包程序，对应着各种最佳实践
- 这类任务适合 Script、固定 Skill 和检查清单，人定义规则，AI 执行并报告证据
- 反模式是让 AI 自己摸索规则，导致清晰问题因理解不一致而变成复杂问题
- 庞杂（Complicated）
- **问题需要专业知识分析，但可以通过证据与方法收敛**，比如分析一个需求影响哪些组件、比较两个技术方案的优劣、TDD
- AI 应先检索代码、规范、环境和历史材料，列出候选方案与不确定项，人再做判断
- 反模式是不读仓库、不看约束，直接生成实现，看起来答案很多，实际上没有一个经过事实校验
- 复杂（Complex）
- **因果关系不能在行动前完全确定**，比如客户真正要解决的问题、展开当前架构拆解需求任务、对某段代码做 debug
- 人应该主导最小、可逆的试验，先明确安全边界与观察指标；AI 负责记录假设、整理反馈和对比结果，以及适量的启发探索
- 反模式是不做需求分析与任务拆解，将人不理解的问题完全让 AI 分析并生成结果，也就是常说的许愿式开发
- 混乱（Chaotic）
- **系统失控，完全不理解要做的是什么**
- 尽量避免进入混乱

**对于同样的问题，不同人的认知模式可能完全不同（比如先分析还是先探索，类似于能力圈），使用 AI 的方式也会截然不同。清晰适合规则与最佳实践，庞杂需要专家分析，复杂需要安全可失败试验，混乱需要先行动以恢复约束。**

这就是为什么有些流程可以沉淀为 Skill，有些决策需要人工审批。认知模式决定了不是所有流程都值得自动化；规则清晰、边界明确、结果可验证的部分，更适合交给 AI 稳定执行。

不管是哪种认知模式，背后都对应着知识的循环。充分消化的知识有助于知识循环，形成团队共识（默契）。工作的价值在于知识的消费，对应着提炼了多少知识、加速了多少知识循环、最终让多少人应用对应的知识。

# 三、基于知识的开发环境设计

## 1、知识作为 Code

为什么是 Code？因为它表达空间足够大、可反复修改、可版本化管理，既对人类友好，也能被 AI 消费。

- Architecture as Code
- 数据流程、组件职责、API 约定等
- 让 AI 可以理解并复用，减少重复解释
- Tests as Code
- API 测试用例、测试脚本、部署配置、测试工序
- 测试就是验收，接管交付流程
- Workflow as Code
- 一定上下文内，尽可能将需求分析、代码实现、接口发布、增量部署、集成测试、代码提交这些动作封装成可复用流程
- 提炼稳定的 Workflow，利用 Skill、Plugin、MCP、Hooks、Scheduler 等实现

**AI Native 开发工作流的本质，就是加速知识循环，提高认知模式，加强工程能力，减少 Human in the Loop 中低价值的搬运工作，从一次次努力阐述上下文的 Chat 过渡到可以协作并被接管的一段段 Workflow。**

这里说的把一切知识看作 Code，并不是说所有东西都必须写成程序。它强调的是工程属性：能不能被版本管理，能不能被比较，能不能被复用，能不能在变化之后留下证据。以前没有被充分提取、散落各处的内容进入工程资产以后，人才真正有机会把**经验**交给团队，交给 AI，从人与人对齐，过渡到人与 AI 对齐。

## 2、聚合仓库

平台软件通常由多个组件组成。对操作系统而言，它们是独立进程；对产品而言，它们是独立交付的功能集合；对 Git 而言，它们往往还有各自的分支与提交边界。

以当前常用的组件仓管理为基准，又以产品或项目交付为边界，可以低成本构建一个聚合仓：组件继续保留自己的仓库，产品仓聚合可交付的最小上下文，在开发环境本地形成一个包含多个组件仓的逻辑聚合仓。**组件仓主要负责实现行为价值，产品仓主要负责实现架构价值。**

产品仓与组件仓都是 Agent 可工作的。

产品仓不放置直接影响行为价值的组件源码，主要负责维护：组件关系、版本矩阵、统一规范、集成测试用例、交付清单和产品级 Skill 等。

所以它不是传统意义上的 Monorepo，而是一种**面向交付上下文的聚合仓**。组件仓负责把代码改准，产品仓负责让跨组件任务找得到路、验得了收。

## 3、定义 Agent 规范

以前的规范通常包括代码规范、分支规范、数据库规范和接口设计规范等，现在还要增加一类：Agent 执行规范，也就是定义 Agent 宪法。

它主要解决**产品仓与组件仓的上下文一致性**问题，并约束 Agent 的工作边界：

- 什么场景必须先读 Registry 和文档
- 什么场景可以直接运行只读检查，什么场景必须人工确认
- 什么时候创建 Worktree，什么时候允许部署，什么时候才能提交
- 什么验证证据必须留下，什么问题不能由 Agent 自己放行

按照渐进式披露设计按需触达：改 Java 就读 Java 规范，触达 API 再读契约与异常规范，改 MyBatis 再加载 Mapper 与 SQL 规范，碰到日志、打包或部署再追加专项约束。这样做的好处是，规范从“大家可能都知道”变成“本次任务明确遵循了什么”。

## 4、SOP 到 Skill

SOP 是人可读的操作说明，Skill 是 Agent 可执行的工序。两者不是简单复制关系。

一段经验只有在以下条件同时满足时，才值得从 SOP 升级为 Skill：它经常发生，输入相对稳定，步骤可以说清，风险有边界，结果能够验证。比如增量部署、测试数据构造、环境巡检、数据库适配、接口文档发布。

一个合格的 Skill 应该告诉 Coding Agent：先读什么，允许做什么，遇到什么情况停止，最后交出什么证据。

软件工程师的角色也随之变化：**从直接治理代码，走向治理 Skill**。Skill 的提炼与应用，本质上也是知识传递。

## 5、知识库的三层设计

为了让知识既能被人理解，也能被 Agent 消费，可以把 AI Native 开发环境组织成三层。这里的层描述的是知识资产承担什么职责，不是简单的目录分类。

- 第一层是事实层
- 领域模型、架构约束、编码规范、API 契约、分支管理、部署配置等
- 当前事实是什么，为什么这样设计，哪些假设仍然有效
- 第二层是工序层
- Skill、Script、测试用例、巡检、部署流程都在这一层
- 在事实已经确认的前提下，下一步依据什么、如何做
- 第三层是治理层
- AGENTS.md、流程规范、权限与审批、Git 和验证证据都在这一层
- 谁可以做，做到哪里，做完怎样证明，出现风险谁来判断

三层不能互相替代。只有 Skill 没有事实层，Agent 不知道该对哪个组件执行；只有文档没有验证，团队不知道它是否仍然正确；只有权限没有流程，人工还是每次都要搬运上下文。

于是，形成这样一条工作流：

事实捕获 → 上下文建模 → 计划与规范路由 → 受控执行 → 真实验证 → 证据回灌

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

# 六、项目实战

前五章解决了两个问题：软件知识应该怎样沉淀，以及 Agent 在什么边界内工作。接下来还要回答一个更现实的问题：这些知识怎样穿过一次真实交付，而不是继续停留在文档、Registry 和 Skill 中？

产品A某定开项目是一个跨组件项目，需求、代码、接口、数据库、部署环境和验收证据分散在不同系统中，任何一个角色看到的都只是局部。真正的摩擦不是缺少某个工具，而是每进入一个环节，团队都要重新解释“为什么做、改哪里、怎样验证”。

因此，这一章不按工具功能展开，而是沿着一条上下文链观察：**工作区 → 需求事实 → 人工确认计划 → 受控实现 → 跨边界验证 → Review → 知识回灌**。我们关心的不是 Agent 做了多少动作，而是每一环接收了什么事实、由谁判断、留下什么证据，又把什么交给下一环。

## 1、创建产品仓

以项目聚合目录作为交付入口。它不合并子组件的 Git 历史，也不改变组件独立提交的边界，只聚合完成一次交付需要共同读取的产品文档、规范、本地运行资产和组件入口。

AGENTS.md 在这里承担知识路由：先说明根目录承接什么、不承接什么，再把跨组件任务引向产品文档；进入子组件以后切换到子仓规则；触达 Java、API、MyBatis、日志或打包时，只加载本次任务真正需要的规范。这样，规则不是一次性塞满上下文，而是在正确时点进入工作流。

目录结构示例：

```text
proda-project/
├─ .codex/              # 放 repo-local skills、hooks 和本地运行资产
├─ docs/                # 放长期产品与项目知识，比如架构设计、代码规范、核心业务流程等
├─ core-webapi/         # 子组件目录保留真实代码仓，进入子仓后再切换到子仓自己的 AGENTS.md；基座独立 Git 代码仓
├─ panel-api/           # panel 独立 Git 代码仓
├─ proda-api-service/   # proda-api 独立 Git 代码仓
└─ AGENTS.md            # 聚合目录启动时加载的 AGENTS.md
```

下面这份 AGENTS.md 是这种路由方式的具体证据：

```markdown
# 仓库指南

## 基本要求
- 总是使用简体中文
- 简洁至上，遵守 KISS
- 本目录是 `proda-project` 聚合规则仓，不直接承接子组件源码提交
- 跨组件任务先看 `./docs/README.md`

## 加载与路由
- 在聚合仓根目录启动 Codex 时，优先使用本文件
- 需要使用 Codex 本地运行资产时，查看 `./.codex/`
- 进入子组件仓后，以子组件仓自己的 `AGENTS.md` 为准

## Standards 路由
- 生成或重构代码前，先判断本次触达面，再按触达面加载对应 `docs/standards` 文档，不要泛泛通读整个 `standards/` 目录。
- 触达 Java / Spring Boot：
  - `docs/standards/PRODA_SpringBoot使用规范.md`
  - `docs/standards/PRODA_代码设计与可读性规范.md`
- 触达 MyBatis / Mapper / XML / SQL：
  - 追加 `docs/standards/PRODA_MyBatis_代码生成与重构规范.md`
- 触达 API / 返回契约 / 错误码：
  - 追加 `docs/standards/PRODA_API与错误码契约规范.md`
  - 追加 `docs/standards/PRODA_异常使用规范.md`
- 触达日志打印：
  - 追加 `docs/standards/PRODA_日志打印规范.md`
- 触达依赖选型 / 工具类 / 发布治理：
  - 追加 `docs/standards/PRODA_依赖与发布治理规范.md`
- 触达打包 / 部署 / DeployX：
  - 追加 `docs/standards/PRODA_打包产物结构约定规范.md`
  - 追加 `docs/standards/PRODA_部署配置与DeployX约定规范.md`

## Standards Skill
- 在聚合仓根目录处理代码生成、重构、评审、部署脚本修改时，优先使用 `./.codex/skills/proda-standards-governor/`。
- 该 skill 负责三件事：
  - 生成前：列出本次应生效的 standards 文档
  - 修改中：提示 MUST 约束与建议约束
  - 完成前：做 standards review 收口

## 完成前 Review
- 完成前必须显式说明：
  - 本次遵循了哪些 `docs/standards` 文档
  - 哪些 MUST 已满足
  - 哪些点未覆盖、只能人工复核，或存在残留风险
- 如果本次触达面包含 MyBatis、API、日志、打包或部署，不能省略对应专项规范的复核说明。

## Hooks 边界
- 不把 Hooks 当主要规范治理手段。
- Hooks 仅适合机械规则，例如：
  - 禁止把新文档直接放到 `docs/` 根目录
  - 扫描明显禁用模式，如 `System.out.println`
  - 执行格式化、编译、静态扫描
- 语义类规范判断仍以 `AGENTS.md + skill + final review` 为主。
```

当目录、路由和基础知识的组织方式稳定下来以后，工作区初始化本身才适合沉淀为 Skill。案例中的 init-aggregate-workspace Skill 负责重复执行已经确认的结构，不负责替团队决定产品边界：

```text
git@git.example.com:aggregate-group/init-aggregate-workspace-skill.git
```

它把容易遗漏的准备动作固定下来：

- 创建约定目录结构
- 放置基础文档
- 初始化 Codex 可读的约束说明
- 准备后续开发、测试、部署所需入口等

![使用 Init Aggregate Workspace Skill 创建聚合目录](./images/init-aggregate-workspace-redacted.png)

工作区解决了知识从哪里进入任务，但还没有解决知识是否真实。下一步不是马上分析代码，而是先捕获未经多次转述的需求事实。

## 2、需求捕获

需求进入研发以后，往往已经变成一句标题、几段转述和零散截图。信息每转述一次，来源、状态、异常场景和验收条件就可能丢失一次。Agent 如果从这类摘要开始工作，只会更快地放大遗漏。

因此，工作流的第一个产物不是方案，而是需求事实。它至少保存需求正文、图片、附件、当前状态、原始来源和待确认项，并与本地工作区建立稳定关联。Codex 负责获取、归档和整理事实；人负责确认来源是否可信、内容是否仍然有效，以及哪些关键背景根本没有写进需求。

在这个案例中，需求来自管理系统时，由 Zentao API Skill 读取结构化数据并下载正文、图片和附件；需求来自 Word、PDF 或 Markdown 时，则通过文档读取能力提取内容。工具可以不同，但目的相同：让后续分析面对原始事实，而不是面对另一段人工 Prompt。

![通过 Zentao API Skill 查找需求并落地到本地](./images/requirement-to-local-redacted.png)

不过，事实被捕获不等于需求已经被理解。需求文字只说明有人提出了什么，并不会自动告诉我们应该改哪个组件、接受什么代价、怎样才算完成。接下来必须把事实放回业务与工程上下文中。

## 3、需求分析与任务拆解

需求文字为什么不能直接推出实现方案？因为同一句需求背后可能同时包含业务规则、历史兼容、项目成本、客户约定和运行风险，而这些知识很少完整写在需求正文里。

这里首先要做 Cynefin 情境判断。如果问题可以通过代码、规范和历史证据分析收敛，它属于庞杂模式，Codex 可以扩大检索范围，专家负责选择方案；如果关键因果关系仍不清楚，它就是复杂模式，团队应该先设计安全、可逆的小实验，而不是要求 Agent 一次生成完整计划。

工程师负责：

- 判断业务目标、异常场景和验收标准是否成立
- 确认架构边界、项目成本和风险接受范围
- 判断哪些假设已有证据，哪些假设需要试验
- 批准任务边界、停止条件和最终计划

Codex 负责：

- 整理需求事实并提出缺失问题
- 检索已有代码、数据、接口、规范和环境差异
- 归纳影响面、不确定项和候选方案
- 在计划确认以后执行实现与验证工序

![Codex 给出的需求实施计划，等待人工确认](./images/implementation-plan-confirm-redacted.png)

计划也不是 Agent 自动生成的一张任务清单，而是连接需求事实与受控执行的契约。它必须写清受影响组件、修改边界、关键假设、验证层级、停止条件和验收责任。以下信息是形成可确认计划时需要补齐的上下文来源：

- 测试环境中的真实页面行为与复现条件
- 需求所属组件、版本边界和当前工作区状态
- 已有实现与本次需求之间的差异
- 相关数据库结构、接口契约和上下游依赖
- 部署、运行和回滚方式

![通过 Chrome Local 读取已登录测试环境，并核对代码仓现状](./images/test-env-and-repo-check-redacted.png)

只有事实、影响面、边界和验收标准都得到人工确认，计划才可以进入执行。此后 Agent 做的不是自由探索，而是在一份可停止、可验证、可回退的计划内推进工作。

## 4、编码与测试

计划确认以后，任务才从理解问题进入受控执行。这一步最容易出现新的误区：既然 Agent 已经知道计划，就让它一次完成全部修改。实际上，计划只是当前事实下的最好判断，执行过程中仍可能发现新的依赖、历史行为和环境差异。

所以执行要保持小切片和短反馈：

- 每次只推进一个清晰任务
- 不扩大修改边界，不顺手重构无关代码
- 遇到新事实时停止执行，返回计划重新确认
- 每完成一个切片，就保留与该切片对应的验证证据

![按计划细化的加密导出接口方案](./images/export-api-plan-redacted.png)

![实现落地后的构建与单元测试验证结果](./images/build-and-unit-test-redacted.png)

代码生成更快，并不意味着验证可以更薄。Agent 很容易围绕自己刚写出的实现补一个 Happy Path 测试，却遗漏兼容性、错误码、权限、数据边界和跨组件行为。人需要确认测试覆盖的是产品风险，而不是只证明代码能够运行。

验证仍然按照“单元测试 → 契约测试 → 集成测试 → 产品能力验证 → 人工验收”逐层展开。明确的领域规则可以通过 TDD 获得快速反馈；接口与 Schema 由契约测试约束；数据库、消息和外部依赖由集成测试验证。

Bundling Test 不替代其中任何一层。它只把同一个产品能力切片涉及的构建结果、契约测试、集成测试、环境检查、人工验收和豁免记录关联起来，让团队能够回答：这项能力目前具备哪些可交付证据，还缺少什么。

![沉淀到产品文档中的接口测试样例](./images/api-test-samples-in-docs-redacted.png)

组件内部验证通过以后，知识还要继续跨越接口、环境和角色边界。否则代码虽然完成，前端、测试和运维仍要重新理解一次变化。

## 5、API 发布

代码完成为什么不等于交付完成？因为代码只存在于组件仓中，而产品行为还要经过接口协作、运行环境和业务验收。每跨过一个边界，如果事实不能继续传递，下一角色就只能重新阅读代码、追问研发或依赖口头说明。

接口契约是第一种跨边界知识。接口发生变化后，需要检查实现与文档是否一致，明确请求响应、错误码、鉴权和兼容性，再把可被前端与测试共同读取的版本发布到约定位置。案例中的 Xiaoyaoji API Skill 固化的是这一段传递工序：

- 检查并更新前后端接口文档一致性
- 查找小幺鸡待发布目录
- 在小幺鸡保存文档

![通过 Xiaoyaoji API Skill 将接口文档发布到小幺鸡](./images/api-doc-publish-redacted.png)

![发布到小幺鸡的接口文档](./images/published-api-docs-redacted.png)

运行环境是第二种边界。增量部署的步骤可以很清晰，但它涉及权限、现有进程、数据状态和回滚成本，所以“可重复”并不等于“可无人批准”。PRODA Dev Incremental Deploy Skill 可以执行打包校验、目录发现、备份、替换、重启和健康检查；人仍然负责批准部署窗口、接受残余风险、判断是否回滚：

- 打包：识别组件打包规范，读取 Git commit 识别代码更新，按照组件打包说明打包
- SSH 连接：按照服务器部署配置，通过 SSH 连接并查找部署目录
- 部署：备份并增量替换打包成果物，按照组件打包目录规范启停组件

![PRODA Dev Incremental Deploy Skill 执行增量部署](./images/incremental-deploy-redacted.png)

业务验收是第三种边界。页面操作、接口结果、截图和报告共同说明系统实际发生了什么。自动化不能替业务方接受结果，但可以把“我测过了”变成其他人能够复查的事实。PRODA Page Operation Report Skill 负责执行并记录已经确认的场景：

- 指明页面操作序列：输入 RULE 语句（指定表或基于历史）、点击搜索、出现导出按钮并点击、填写表单（是否加密、是否切分文件等多种场景）
- Playwright 执行浏览器自动化测试并截图验证
- 将执行步骤和截图生成测试报告

![PRODA Page Operation Report Skill 生成的页面操作测试报告](./images/page-operation-report-redacted.png)

至此，需求事实已经穿过代码、契约、环境和验收场景，形成一组可以追溯的验证证据。最后还需要一次 Review，把这些结果收回版本控制和知识基准，而不是让证据散落在任务现场。

## 6、Code Review

为什么最后还需要 Review？因为一次任务即使功能正确，也可能留下过期文档、遗漏测试、临时文件和无法追溯的风险。若这些差异不回到知识基准，下一次任务仍会从错误或不完整的上下文开始。

因此，Review 检查的不只是代码有没有改对，还要回答：本次遵循了哪些规范，影响面是否完整，分层验证是否形成证据，接口与文档是否同步，哪些风险由谁接受，哪些临时资产必须清理。Git 在这里记录的不只是代码版本，也是知识资产如何演进。

工作区收口时，需要分别确认组件代码、产品文档、Skill、测试资产和证据的提交边界，避免把无关修改混入同一个结论。能通过的检查要留下结果，无法执行的验证要说明原因，不能把没有条件验证写成已经通过。

![Review 发现未纳入版本控制的 Skill 与文档链接](./images/review-untracked-assets-redacted.png)

Git Hook 发生在 Git 生命周期中，适合格式化、静态扫描和明显禁用模式等机械检查；Codex Lifecycle Hook 发生在 Agent 工具调用或会话生命周期中，适合策略提醒、审计和确定性校验。两者都不能判断业务语义，也不能替人批准风险。

PreToolUse 这类 Lifecycle Hook 可以在工具调用前执行确定性检查，但检查通过只代表对应机械规则满足，不代表代码、契约和验收已经完整。语义判断仍然依赖 AGENTS.md、Skill、分层验证和人工 Review。

![完成前的构建验证与规范复核说明](./images/pre-merge-build-review-redacted.png)

## 7、效果对比

以下数字由 Codex 统计：改造前后各观察 30 个任务，连续统计 4 周的效果如下。

![改造前后效果对比（30 个任务 × 4 周）](./images/before-after-comparison.png)

这些指标分别观察工作流的不同位置。计划耗时和人工补充轮数观察的是知识基准能否减少上下文重建；Review 后返工和首次通过率观察的是规范、计划与验证有没有前移；证据完整率观察交付结论能否追溯；Skill 的成功与中止则观察重复工序是否具备稳定边界。

因此，7 次中止不能简单解释为失败。当事实不足、权限不足或风险超界时，Agent 停止执行并交还人工判断，说明控制面正确生效。真正危险的反而是缺少条件却继续执行，最后用不完整证据宣布完成。真正需要追求的不是 Skill 调用次数，而是在不增加返工和风险的前提下，减少上下文重建与重复工序成本。

回到整章，产品A定开项目说明的不是某几个工具怎样串起来，而是知识怎样完成一次循环：事实进入工作区，人工把事实转化为边界和计划，Codex 执行可验证工序，测试与验收生成证据，Review 再把结果更新为下一次任务的知识基准。**从 Chat 到 Workflow，真正被重构的不是聊天方式，而是组织知识进入交付、接受验证并持续更新的方式。**

# 七、面向未来的知识工程

回到最开始的问题：为什么代码生成已经明显加速，软件交付却没有自动变快？

因为代码只是交付链路中的一个中间产物。一个需求真正进入生产，要经过业务理解、架构判断、任务拆解、代码实现、跨组件协作、环境验证、风险接受和最终验收。只提高代码生成速度，并不会自动消除这些环节中的知识断层。从知识工程视角重新理解软件工程：**软件可以被看作知识的可执行形式，但文件和代码本身并不等于知识已经产生价值。**

如果知识只被生产、没有在任务中被消费，它只是库存；如果知识被使用、却没有经过真实验证，它可能只是过期的假设；如果验证结果没有回灌，团队就会在下一次任务中重复犯错。这也是强调不断升级认知模式，不断加强工程能力的原因。

看清认知模式，有助于人机协作：清晰问题明确规则，庞杂问题需要专家分析判断，复杂问题设计安全可逆的探索实验，混乱问题首先要止损并恢复约束。自动化的边界不是由模型能力决定，而是由问题的因果关系、风险、可逆性和验证能力决定。

为了让知识能够进入任务，我们建立了三层架构：基于领域模型、API 契约、代码规范的基础事实层，基于 Skill、Script、巡检任务的执行工序层，以及基于工作流定义、任务表盘的治理反馈层，最终形成具有工程属性的知识循环。

DSPM 与产品A的案例说明了如何构建知识基准与 API 交付流程，这套流程在大模型与 Coding Agent 的军备竞赛中保质期越来越短，但对于知识的提炼、应用、消费依然有效。真正可用的知识大都具有不可言说性，它们不会自动显现，都需要团队不断精炼出那些真正的“**Know-how**”，如何应用这些知识又回到了认知模式上。

软件开发的刻板印象还在，面向 CRUD、面向最后交付日期开发、许愿式开发的场景也还在。AI Native 不是追求无人值守，也不是把所有流程交给 Agent。它追求的是：让确定性工序更稳定，让专家判断获得更多证据，让复杂问题更早暴露不确定性，让每次交付都能够成为下一次任务的知识输入。软件工程师的工作方式发生了变化：从亲自编码，到驾驭 AI 编码；从治理代码，到治理 Skill；从人人对齐，到人机对齐。所谓“Garbage In, Garbage Out”，软件工程师的价值定位从来没有迁移过，只不过有了 LLM 加持，交付软件的成本降低了，但交付正确的软件依旧很难。

最后，为了好的软件架构持续斗争！

---

**参考资料**

- [Spec-kit](https://github.com/github/spec-kit/blob/main/spec-driven.md)
- 《软件设计的哲学》
- 《Clean Code》与《Clean Architecture》
- [Grady Booch：感谢 AI，第三个软件黄金时代来了](https://www.youtube.com/watch?v=OfMAtaocvJw)
- [吴恩达：Three Key Loops for Building Great Software](https://canwinai.cn/en/frontier/loop-engineering-three-key-loops)
- [Codex Use Cases](https://learn.chatgpt.com/use-cases)
- 《个人知识》——迈克尔·波兰尼
- [Cynefin Framework](https://cynefin.io/wiki/Cynefin_Domains)
- [InfoQ：AI 确实可以用任何手段、写任何东西，但你得是个“中年老登”](https://www.infoq.cn/article/l2lF7aoPeLGlotlX1tdt)
