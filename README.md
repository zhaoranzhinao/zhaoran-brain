# Zhaoran — a cloud brain for embodied robots

**Robots can backflip. You still don't have one at home.**

Not because they are unaffordable. Because four things were never solved — and all
four are engineering problems, not hardware problems.

*What follows: the four problems, what actually ships inside one space, how a vendor
hands a robot over without ever running a cloud bill, and what a turn really costs.*

## Why the consumer market never opened

**Before you buy.** An edge controller does what it was taught. Take it into a room it has not mapped, a mall it has no navigation for, and someone has to push it around once before it half-remembers. Every new place is a new setup job.

**After you buy.** Running a robot's brain costs money every single day, and nobody can tell you how much. If the bill scales with conversation length, it becomes a thing you are afraid to use.

**When it matters.** A single model provider goes down, gets rate-limited, or degrades under load. For a chatbot that is a slow reply. For a robot it means the decision layer is gone mid-task — reflexes still fire, comprehension does not.

**When a family shares it.** Two parents, a child, a grandparent, a visiting relative. Each needs their own history, their own allergies, their own name. Without real isolation, the "family robot" is one public chatbot being passed around the room, confusing everyone.

## What we host

The part an edge controller cannot do: understanding a sentence nobody scripted, knowing where it is in a place it has never seen, and remembering who lives here.

**One robot, one space, one key, one claim code.** Not one key shared by everyone.

A *space* is a dedicated tenant: its own memory store, its own knowledge bases, its
own quota, its own bill. One robot, one tenant, no shared state at all.

## Inside one space — this is what the others do not ship

| Layer | What it does |
|---|---|
| **Space-level routing model** | One per space. Reads the request, decides which domain agent handles it, and whether they run in series or in parallel. |
| **18 domain agents** | The current template ships 18 agents, 70+ skill points (health, diet, childcare, eldercare, finance, emergencies, social obligations …). |
| **One shared long-term memory store** | Shared by all 18 agents inside that space. Switch topics and the robot does not lose the thread, because memory is not per-agent. |
| **Per-track knowledge bases** | Each agent carries its own sub-track knowledge base, so domain answers stay grounded. |
| **One space-level persona** | Identity and speaking style are set once, at the space layer, and never pushed down into agents. However the router dispatches, the user is talking to the same character. |
| **Space-level quota and bill** | Independent quota, independent billing, independent audit trail. |

The 18 agents shipped in the Family & Health template:

    Robot · memory dialogue          Robot · motion execution
    Robot · visual scene understanding
    Household coordination           Daily-life skills
    Meal planning & purchasing       Health & medication
    Elder care                       Emotional companionship
    Guest reception                  Emergency first aid
    Child education                  Errand & task coordination
    Hobbies & growth                 Social etiquette & ceremonies
    Pet care                         Personal finance
    Device identity

The first three are what make it embodied rather than conversational: memory
dialogue, motion execution, and visual scene understanding are the agents that
touch the coordinates and the skill dispatches described below.

That combination — routing model + shared memory + per-track knowledge + one persona — is the actual product. The model call is the commodity underneath it.

## The long-term memory store is not a document store

Most "memory" products store chat history and retrieve it later. That is a notebook.
The long-term memory store here holds three completely different kinds of state, and
they are never collapsed into one thing:

| Stored in long-term memory | Why the robot needs it |
|---|---|
| **People profiles** | Who lives here, who is visiting, what they cannot eat, what they are called. Told once, remembered. Deleted by one sentence — the profile and its memories are physically removed, not flagged. |
| **Spatial coordinates reported by the robot** | A place record holds device, map id, floor, label and aliases, x / y / z plus yaw, the coordinate frame, a confidence value and a source timestamp. Motion is only issued against a known pose. Without coordinates the brain does not guess a move — it asks or waits. **No blind commands.** |
| **Skills** | A task captured once, then replayed. Every dispatch carries a version, a safety level, a success check and a list of abort conditions, so the edge can refuse or stop a step on its own. |

Knowledge bases answer "what does it know". The long-term memory store answers
"who is here, where am I, and what have I learned to do" — and that is the part
that drives hardware.

## One job → the whole workshop

An industrial arm today is extremely capable and completely rigid: change the task and
an engineer has to re-teach it on site, billed by the day.

With a cloud brain the loop is different:

    the robot captures the task from several angles
      -> the brain learns the sequence
      -> it is solidified into a skill
      -> the skill is pushed down to the edge controller
      -> the edge cerebellum executes it locally, at full speed

Capture once and that station is done. Capture ten and the robot covers ten stations.
Capture the workshop and one robot covers the workshop. The cloud keeps the skill
library; the edge keeps the reflexes. Capture, solidification and deployment are
built and running.

## Industry templates

Today there is **exactly one template: Family & Health**, with 18 agents. That is a starting point, not the ceiling. Industrial, daily-life, work-and-study tracks follow the same structure.

Custom tracks are built through **business discussion**, not a self-serve button:

- A vendor tells us their track, we build the agents for it, then the template is reused for batch delivery.
- A customised product is **not listed publicly** on the platform, and we do not publish which vendors customised what.
- It is **not an exclusive buyout**. The same track can be delivered to another vendor — we simply never expose one client's customised product to the public catalogue.

## How delivery works

This is the part that decides whether a vendor signs.

    Step 1  Trial key
            A public API space, free key, 50,000 tokens/day for 14 days.
            No meeting. No contract. Connect your own robot.

    Step 2  End-side validation
            Does your robot have the mic array, the motion interface, the vision interface?
            Does a real conversation actually drive the hardware? The same key does not
            mix identities across robots, so you test one machine, then the next.

    Step 3  Business discussion
            Which track, how many units, what the end-side integration looks like.
            Written up, not hand-waved.

    Step 4  Batch provisioning
            N independent spaces + N keys + N transfer codes, generated at once.
            The vendor exports their own space list and decides who receives which code.

    Step 5  Handover
            The transfer code ships with the robot. The end user opens the mini program,
            enters the code, and ownership moves to their account — space name,
            delivery item and memory library renamed together.

    Step 6  Vendor steps out
            Top-ups, per-token billing, bills, memory and support are all handled here.
            The vendor carries no cloud cost and no support desk.

## The hub — how work is actually routed

A hub space is where one coordinator handles an ordinary conversation, and dispatches real work to the lightweight agents published inside the same space.

- Ask a plain question, the hub answers it directly.
- Ask for something that needs a specialist, the hub decides **which** agents to call, and whether to run them **in series or in parallel** — the routing model decides per task, not by a fixed script.
- Every agent published in that space enters the candidate list automatically. New capabilities need no configuration.
- Templates and delivered copies never enter the candidate list — so one customer's assistant can never be dispatched on another customer's task.
- Coverage today: secretarial/office work, product copywriting, and the agents already live. More tracks are added continuously.

## Pricing

| Tier | What you get | Price |
|---|---|---|
| **Trial — API space** | Public space, free key, 50,000 tokens/day × 14 days | Free |
| **Integrator / developer** | One dedicated space: key, docs, SDK, own memory store and document library, 10M tokens. **Resale rights — you set your own price.** | ¥999 one-time |
| **Robot vendor** | One dedicated space **per robot** + key + transfer code, 10M tokens. Resale rights, volume tiers. | ¥1,999 per robot |
| **Agent hub — end user** | A **dedicated copy** of the hub agent provisioned under your own name, with its own long-term memory and document library (upload your own files), 3M tokens. 50k free tokens to try first, no expiry. | ¥199 one-time |

One-time licence. No expiry, no subscription, no monthly reset. When quota runs out you top up per token; the licence fee is never charged twice.

**The integrator tier is deliberately priced to leave margin on the table.** A developer can resell a space to their own client at their own price. We do not interfere with your pricing.

## Numbers, from the platform's own ledger

| Metric | Value |
|---|---|
| Real billed turns, one account, every line inspectable | **196** |
| Cost per turn | **¥0.0092** (~US$0.0013) |
| Tokens per turn | ~3,888 |
| Model calls per turn | 1.64 — billed as **one line**, not four |
| Failover takeover | **0.23–1.03 s**, conversation continues |
| Controlled test | 801 turns / 3,166 model calls / 6.57M tokens / ¥4.44 |

At 100 turns a day, one robot's cloud brain costs under ¥28 a month. That is the difference between a device people show guests and a device people switch off.

## Cost is the gate

A robot nobody can afford to run is a robot that stays switched off. This is the
single number that decides whether embodied AI ever reaches an ordinary home, so we
treat cost as a product feature, not an ops metric.

Three places money leaks in a typical stack, and what we do instead:

| Leak | Common implementation | What we do |
|---|---|---|
| Replaying the whole history every turn | Input grows with the conversation; message fifty costs many times message one | Gateway trims to what this turn actually needs; input stays flat |
| Paying twice for identical prefixes | No cache ordering | Static text ordered first so it hits cache — measured 68% cheaper on the same 8,619-token input |
| One turn billed as dozens of lines | Cannot be audited, cannot be capped | Every call inside a turn is aggregated into **one line** before billing |

Real numbers from the platform ledger:

- **¥0.0092 per turn**, ~3,888 tokens, 1.64 model calls
- Controlled test: 801 turns, ¥4.44 total → **¥0.00555 per turn** floor
- 100 turns a day → **under ¥28 a month** per robot

For scale: a stack that replays ~300 tokens of history per turn without trimming is
carrying ~15,000 tokens of input by turn 50 — several times ours, on every message,
for the life of the device. *(Estimate derived from our own token counts, not a
competitor benchmark.)*

That is the difference between a robot people show guests and a robot people
switch off.

## Under the hood

- **Gateway context trimming** — only what this turn needs enters the prompt; input does not accumulate with history.
- **Failover, not dual-run** — backup fires only when the primary stalls on first token; repeated failure trips a breaker. Cost does not double.
- **Space-level memory** — all agents in a space share one memory store; nothing leaks across spaces.
- **One line per turn** — every model call inside a turn is aggregated before the user sees a bill.
- **Deletion is deletion** — a person's profile and memories are physically deleted, not flagged.

## Compliance

ICP filing 粤ICP备2026070837号-2 · Public security filing 粤公网安备 44532202000174号

Model and algorithm filings are complete for every provider in the failover pool;
filing numbers are provided during procurement due diligence. We do not advertise
which model vendors we route to.

## Start here

Developer console and a free key: https://workbench.zhaoranai.icu/dev/

We do not make hardware and we do not name hardware partners.

---

## 中文说明

# 昭然智脑 —— 具身机器人的云端大脑

**机器人会后空翻了，可你身边还是一台都没有。**

不是买不起。是四件事一直没人解决。

## 为什么普通人的市场一直没打开

**买之前**：端侧只会做被教过的事。进了没建图的家、没有导航的商场，得有人推着它跑一遍才能暂时记住。换一个陌生环境，就得重新教一遍。

**买之后**：机器人的大脑每天都要花钱，而且没人能说清花多少。账单要是跟着对话变长而涨，这东西就成了"不敢用"。

**该顶用的时候**：某一家大模型限流、熔断、降级。对聊天软件只是"回得慢一点"，对机器人是**决策中枢在任务途中没了**——端侧反射还在，理解断了。

**一家人共用一台的时候**：爸爸妈妈、孩子、老人、来客，各要各的病史、口味、称呼。做不到真隔离，"家庭机器人"就只是一台公版助手在屋里轮流用。

## 我们托管的，是端侧做不了的那部分

听懂一句没教过的话，在一个没见过的房间里知道自己在哪，记得住这个家里谁是谁。

**一台机器人，一个独立空间，一把 Key，一个转让码。** 不是一把 Key 给所有人用。

## 一个空间里有什么 —— 这才是别人没有的

| 层 | 作用 |
|---|---|
| **空间级路由模型** | 一个空间一个。读这句话、判断归哪个领域智能体、决定串行还是并行。 |
| **18 个领域智能体** | 当前模板 18 个 Agent、70+ 技能点（健康、膳食、育儿、养老、理财、应急、人情往来…）。 |
| **一份共享的长期记忆库** | 空间内 18 个 Agent 共用同一份。换个话题不失忆，因为记忆不是按 Agent 切的。 |
| **各赛道的子赛道知识库** | 每个 Agent 挂自己的知识库，专业问题有依据。 |
| **统一的空间级人格** | 身份和说话方式定在空间层，不下放到领域层。无论路由到谁，用户面对的始终是同一个人。 |
| **空间级额度与账单** | 独立额度、独立计费、独立审计。 |

家庭与健康模板里就是这 18 个：

    机器人·记忆对话          机器人·动作执行          机器人·视觉场景理解
    家务统筹                 生活技能                 膳食采购
    健康用药                 养老照护                 情绪陪伴
    接待                     应急急救                 育儿教育
    事务协同                 兴趣成长                 人情仪式
    宠物照护                 理财投资                 设备身份

前三个决定了它是"具身"而不是"聊天"：记忆对话、动作执行、视觉场景理解——
碰坐标和技能下发的正是这三个。

路由模型 + 共享记忆 + 子赛道知识库 + 统一人格，这四件凑齐才是产品。模型调用只是底下那层商品。

## 这里的长期记忆库，不是文档库

市面上的记忆产品，多数是把聊天记录存起来再检索——那是笔记本。我们的长期记忆库存的是三种完全不同的状态，而且从不混成一件事：

| 长期记忆库里存什么 | 为什么机器人需要 |
|---|---|
| **人物档案** | 这个家里谁是谁、谁不能吃什么、该怎么称呼。告诉它就记住，一句话就能删掉——档案和对应记忆是物理删除，不是打标记。 |
| **机器人回传的空间坐标** | 一条地点记录带设备号、地图 ID、楼层、叫法与别名、x / y / z 与朝向角、坐标系、置信度和来源时间戳。动作只能在已知位姿上下发；没有坐标，大脑不会猜着动，而是先确认或等待。**不乱下发。** |
| **技能** | 一次采集，之后可复现。每次下发都带版本号、安全等级、成功校验和一组中止条件——端侧自己就能拒执行或中途停下。 |

分工很清楚：**知识库管"懂什么"，长期记忆库管"记得谁、自己在哪、学会干了什么"**——驱动硬件的是后者。

## 从只会干一个活，到整个车间都会干

现在的工业机器人很强，也很死：换一个活，就要专业工程师到现场重新示教，按人天计费。

有了云端大脑，这个循环变了：

    机器人多角度拍摄
      → 云端大脑学习这段流程
      → 固化成一项技能
      → 下发到端侧小脑
      → 小脑本地高速执行

采一次，一个工位就会了。采十个，十个工位都会。把整个车间采完，一台机器人就能干整个车间的活。
云端管技能库，端侧管反射。**采集、固化、下发这条链路已经跑通。**

## 行业模板

现在**只有一个模板：家庭与健康**，里面 18 个 Agent。这只是起点，不是天花板。工业、日常生活、工作学习等赛道按同一结构陆续推出。

定制的赛道走**商务洽谈**，不是自助按钮：

- 厂商说明自己的赛道，我们把该赛道的智能体逐个做出来，形成模板，之后无论 10 套还是 1000 套都是批量自动交付。
- 定制过的产品**不在开放平台公开上架**，也不对外披露是哪家厂商定制的。
- **不是买断赛道**。同一条赛道仍然可以提供给其他厂商，只是任何一家的定制产品都不会出现在公开目录里。

## 交付怎么走

这一段决定厂商愿不愿意签。

    第一步  试用 Key
            公共 API 空间，注册即得，每天 5 万 Token、连续 14 天。
            不用见面、不用签约，自己接自家机器人。

    第二步  端侧验证
            你的机器人有没有麦克风阵列、动作接口、视觉接口？
            一轮真实对话能不能驱动硬件？同一把 Key 接不同机器人不串身份，
            测完这台测下一台，不必重新申请。

    第三步  商务洽谈
            要哪个赛道、多少台、端侧怎么接。写成方案，不靠饭桌口头说。

    第四步  批量生成
            N 个独立空间 + N 把 Key + N 个转让码，一次生成。
            厂商在后台导出自己名下的空间清单，自己决定哪个码给哪个终端。

    第五步  过户交付
            转让码随机器人发出。终端用户打开小程序填码，空间归属转到本人名下，
            空间名、交付条目、记忆库三处同步改名。

    第六步  厂家退场
            充值、按量计费、账单、记忆、售后全部由平台承担。
            厂家不背云端成本，也不用养客服。

## 中枢：多智能体到底怎么派活

中枢空间里，一个协调智能体负责日常对话，同时把真正的活派给同一空间里已发布的轻量智能体。

- 寒暄、问能力，中枢自己回答，不占子智能体。
- 需要专人干，中枢判断**派给谁**、**串行还是并行**——由路由模型按任务现场判断，不是写死的流程。
- 该空间里**任何一个已发布的智能体都会自动进入候选**，新增能力不用配置。
- 模板和已深度拷贝交付出去的实例**永远不进候选**——一个客户的助手不可能被派去干另一个客户的活。
- 目前覆盖：秘书办公、产品文案等已上线赛道，后续持续铺满。

## 价格

| 档位 | 拿到什么 | 价格 |
|---|---|---|
| **试用 · API 空间** | 公共空间、Key、每天 5 万 Token × 14 天 | 免费 |
| **开发者 / 集成商** | 独立空间 + 文档 + SDK + 独立记忆库与文档知识库 + 1000 万 Token，**可转售、自定价** | 999 元，一次性 |
| **机器人厂家** | 每台机器人一个独立空间 + Key + 转让码 + 1000 万 Token，可转售，批量阶梯价 | 1999 元 / 台，一次性 |
| **协作中枢 · 终端用户** | **深度拷贝**一份以本人昵称命名的中枢智能体副本，带独立长期记忆库与文档知识库（可上传自己的文档），300 万 Token，先送 5 万试用不设期限 | 199 元，一次性 |

一次性授权，不设期限，额度不清零，用尽按 Token 实扣，授权费不重复收取。

**开发者档位刻意留了利润空间**：可以转售给自己的客户、自己定价，平台不干预。

## 数字来自平台账本

| 指标 | 实测值 |
|---|---|
| 真实账单轮次（可逐条展开） | **196** |
| 单轮费用 | **0.0092 元** |
| 单轮 Token | 约 3,888 |
| 每轮模型调用 | 1.64 次（账单只出**一行**） |
| 容灾接管 | **0.23~1.03 秒**，对话不中断 |
| 受控压测 | 801 次对话 / 3,166 次调用 / 657 万 Token / 4.44 元 |

每天 100 轮，一台机器人的云端大脑月成本不到 28 元。这就是"拿来给客人看"和"买回来关掉"的区别。

## 成本就是那道门槛

一台养不起的机器人，最后一定是关着的。Token 成本决定普通人到底能不能用得起，
所以在我们这里它是产品特性，不是运营指标。

常见做法里钱从三个地方漏掉，我们分别怎么堵：

| 漏在哪 | 常见做法 | 我们怎么做 |
|---|---|---|
| 每轮把整段历史重新灌进去 | 输入随对话变长，第五十句比第一句贵好几倍 | 网关裁剪到本轮真正需要的内容，输入不随轮次累积 |
| 相同前缀反复付费 | 不做缓存排序 | 把不变的静态文本排在前面，让它命中缓存——同一份 8,619 Token 输入，实测便宜 68% |
| 一轮对话拆成几十行账 | 既没法审，也没法控 | 一轮内所有调用先聚合成**一行**再出账 |

平台账本上的真实数字：

- **单轮 0.0092 元**，约 3,888 Token，1.64 次模型调用
- 受控压测：801 次对话共 4.44 元 → 单次下限 **0.00555 元**
- 每天 100 轮 → 一台机器人**每月不到 28 元**

量级对比：如果一个方案每轮把约 300 Token 的历史原样回灌、不做裁剪，到第 50 轮时
光输入就有约 15,000 Token——是我们的好几倍，而且是每一条消息、整整一台机器的生命周期都在付。
*（这是按我们自己账本的 Token 结构推算，不是竞品实测价。）*

这就是"拿来给客人看"和"买回来关掉"的区别。

## 底层

- **网关上下文裁剪**：只放本轮真正需要的，输入不随历史累积
- **容灾不双跑**：主模型首字卡住才切备用，连续失败进熔断，成本不翻倍
- **空间级记忆**：同空间共用一份，空间之间互不可见
- **一轮一行账**：一轮内所有调用先聚合再出账
- **删除是真删除**：人物档案与记忆物理删除，不打标记

## 合规

ICP 备案 粤ICP备2026070837号-2 ｜ 公安联网备案 粤公网安备 44532202000174号

容灾池内每家模型服务商的算法与服务备案均已完成，备案编号在采购尽调时提供。
我们不对外披露具体路由到哪些模型厂商。

## 入口

开发者控制台与免费 Key：https://workbench.zhaoranai.icu/dev/

不做硬件，不绑定任何硬件厂商。
