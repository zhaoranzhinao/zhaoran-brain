# Zhaoran — a cloud brain for embodied robots

**One robot, one space.** A robot vendor generates N spaces, N keys, N transfer
codes. The end user redeems a code inside the WeChat mini program, ownership
moves to their account, and the vendor steps out. Billing, top-ups, memory and
support stay with the platform from then on.

> Public documentation surface. The platform implementation is not open source.

## The three problems we actually solve

Robot vendors already have models and agents. What breaks in production is
narrower, and nastier:

1. **The decision layer dies mid-task.** Not "the answer is slow" — the robot
   stops being able to plan. Edge reflexes still fire; comprehension does not.
2. **Token cost grows with usage.** Most stacks re-inject the whole history
   every turn, so the hundredth message costs many times the first. The more
   users, the more you lose. That is an architecture defect, not an ops problem.
3. **A family shares one robot.** Father, mother, child, a visiting relative —
   each must keep a separate profile, history and medical note. Without real
   isolation, the "family robot" is just a public chatbot being passed around.

## What we sell is a delivery chain, not an API key

| Tier | What you get | Price |
|---|---|---|
| **Trial — API space** | Public API space, free key, 50,000 tokens/day for 14 days. No sales call, no contract. | Free |
| **Integrator / developer** | One dedicated space: key, docs, SDK, own memory store and document library, 10M tokens. **Resale rights — you set your own price.** | ¥999 one-time |
| **Robot vendor** | One dedicated space **per robot** + key + transfer code, 10M tokens. Resale rights, wholesale tiers by volume. | ¥1,999 per robot |
| **Agent hub — end user** | A dedicated agent instance cloned under your own name, with its own long-term memory and document library (upload your own files), 3M tokens. Try it first with 50k free tokens, no expiry. | ¥199 one-time |

One-time licence. No expiry, no subscription, no monthly reset. When the
quota runs out you top up per token; the licence fee is never charged twice.

**The integrator tier is deliberately priced to leave margin on the table.**
A developer can resell the space to their own client at their own price.
The platform does not interfere with your pricing.

**Why the trial exists first:** no vendor wires a brain into a product line on
a hunch. They take a key, connect their own robot, and check whether the end
side actually works. Same key across different robots does not mix identities —
test one machine, then the next, without reapplying.

## Handover: the part nobody else does

    vendor orders 1000 robots
      -> 1000 independent spaces + 1000 keys + 1000 transfer codes
      -> each space: own memory, own knowledge base, own quota, own bill
      -> vendor ships the transfer code with the robot
      -> end user redeems it in the mini program -> ownership transfers
      -> vendor exits. Platform runs top-ups, billing, memory, support.

The space is the delivery unit, not the key. There is no "one space, many
robots" resale model. After handover the end user pays per turn and audits
their own bill; the vendor carries no cloud cost and no support burden.

## Numbers, from the platform's own ledger

| Metric | Value |
|---|---|
| Real billed turns (one account, every line inspectable) | **196** |
| Cost per turn | **¥0.0092** (~US$0.0013) |
| Tokens per turn | ~3,888 |
| Model calls per turn | 1.64 (billed as **one line**, not four) |
| Failover takeover | **0.23–1.03 s**, conversation continues |
| Controlled test | 801 turns / 3,166 model calls / 6.57M tokens / ¥4.44 |

At 100 turns a day, one robot's cloud brain costs under ¥28 a month.

## Under the hood

- **Gateway context trimming.** Only what this turn needs enters the prompt. Input size does not accumulate with history.
- **Failover, not dual-run.** Backup fires only when the primary stalls on first token; circuit breaker on repeated failure. Cost does not double.
- **Space-level memory.** All agents inside one space share one memory store, so switching topics does not cause amnesia; nothing leaks across spaces.
- **One line per turn.** Every model call inside a turn is aggregated before the user sees a bill.
- **Deletion is deletion.** A real delete of a person's profile and memories, not a soft flag.

## Compliance

ICP 粤ICP备2026070837号-2 · Algorithm filing 网信算备11010823483901230065号 ·
Backup model filing Beijing-DeepseekChat-202404280016

## Start here

Developer console and free key: https://workbench.zhaoranai.icu/dev/

We do not make hardware and do not name hardware partners.

---

## 中文

# 昭然智脑 —— 具身机器人的云端大脑

**一台机器人，一个独立空间。** 厂家按台数生成空间、Key 与转让码；终端用户在小程序填码，
空间归属当场过户到本人名下，厂家随即退场——计费、充值、记忆、售后从此由平台承担。

> 本仓库仅为对外说明与接口入口，平台实现代码不开源。

## 我们真正解决的三件事

机器人厂商不缺模型，也不缺 Agent 框架。真正在生产里翻车的是这三件：

1. **决策中枢在运行途中失能**——不是回答慢，是不会规划了。端侧反射还在，理解断了。
2. **Token 成本随使用膨胀**——每轮把历史整段回灌，第一百句比第一句贵几倍，用户越多亏得越多。这是架构缺陷，不是运营能补的。
3. **一家人共用一台机器人**——爸爸、妈妈、孩子、来客，各要各的档案、病史与偏好。做不到真隔离，"家庭机器人"就只是公版助手轮着用。

## 我们卖的不是 Key，是交付链路

| 档位 | 拿到什么 | 价格 |
|---|---|---|
| **试用 · API 空间** | 公共 API 空间，注册即得 Key，每天 5 万 Token、连续 14 天。不用见人、不用签约。 | 免费 |
| **开发者 / 集成商** | 独立空间：Key、对接文档、SDK、独立记忆库与文档知识库、1000 万 Token。**可对外转售，自行定价。** | 999 元，一次性 |
| **机器人厂家** | **每台机器人**一个独立空间 + Key + 转让码，1000 万 Token。可转售，批量有阶梯价。 | 1999 元 / 台，一次性 |
| **协作中枢 · 终端用户** | 以本人昵称克隆一个专属智能体实例，带独立长期记忆库与文档知识库（可上传自己的文档），300 万 Token。先送 5 万 Token 试用，不设期限。 | 199 元，一次性 |

一次性授权，不设期限，额度不清零，用尽按 Token 实扣，授权费不重复收取。

**开发者档位刻意留了利润空间**：开发者可以把空间转售给自己的客户、自己定价，平台不干预。

**为什么必须先免费试用**：没有厂家会拍脑袋把云端大脑接进产品线。他先拿一条 Key，接自家机器人，
验证端侧到底通不通、有没有用。同一把 Key 接不同机器人不会串身份——测完这台测下一台，不必重新申请。

## 过户：别人不做的那一段

    厂家下单 1000 台
       → 生成 1000 个独立空间 + 1000 把 Key + 1000 个转让码
       → 每个空间独立：记忆库 / 知识库 / 额度 / 账单
       → 厂家把转让码随机器人发出
       → 终端用户在小程序填码 → 空间归属过户
       → 厂家退场，平台承担充值、计费、记忆与售后

空间是交付单元，不是 Key。没有"一个空间挂多台机器人"的分售方式。
过户之后终端自己按量付费、自查账单，厂家不承担云端成本，也不承担售后。

## 数字来自平台账本

| 指标 | 实测值 |
|---|---|
| 真实账单轮次（可逐条展开） | **196** |
| 单轮费用 | **0.0092 元** |
| 单轮 Token | 约 3,888 |
| 每轮模型调用 | 1.64 次（账单只出**一行**） |
| 容灾接管 | **0.23~1.03 秒**，对话不中断 |
| 受控压测 | 801 次对话 / 3,166 次调用 / 657 万 Token / 4.44 元 |

每天 100 轮，一台机器人的云端大脑月成本不到 28 元。

## 底层

- **网关上下文裁剪**：只放本轮真正需要的内容，输入不随历史累积
- **容灾不双跑**：主模型首字卡住才拉备用，连续失败进熔断，成本不翻倍
- **空间级记忆**：同空间内全部智能体共享一份记忆，换话题不失忆；空间之间互不可见
- **一轮一行账**：一轮内所有模型调用先聚合，再给用户看
- **删除是真删除**：人物档案与记忆物理删除，不是打标记

## 合规

粤ICP备2026070837号-2 ｜ 主模型算法备案 网信算备11010823483901230065号 ｜ 备用模型 Beijing-DeepseekChat-202404280016

## 入口

开发者控制台与免费 Key：https://workbench.zhaoranai.icu/dev/

不做硬件，不绑定任何硬件厂商。
