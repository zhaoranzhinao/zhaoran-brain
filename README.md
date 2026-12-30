# Zhaoran — a cloud brain for embodied robots

Robots ship with sensors, actuators, and a shell.
They do not ship with a mind that remembers the person standing in front of them.

Zhaoran hosts that layer. One endpoint connects a robot to persistent memory,
agent routing, model failover, and a token bill you can actually audit.

> This repository is the public documentation surface.
> The platform implementation is not open source.

## What it does

- **One brain per robot.** Memory is scoped per device, not per account. Two robots in the same house never share a mind, and two people talking to one robot never share a profile.
- **Never goes silent mid-sentence.** If the primary model stalls, the gateway switches to a backup provider and finishes the answer instead of dropping the turn.
- **Cost that does not creep.** Context is trimmed at the gateway to what this turn actually needs, instead of re-sending the whole history and paying for it again every message.
- **A bill you can read.** Input, output, cached hits, per-turn price, and running balance are exposed as data — not as a monthly surprise.

## What it is not

- Not another chatbot builder.
- Not a robot vendor. Zhaoran makes no hardware and names no hardware partners.
- Not a per-seat subscription. A robot connects with a key; usage is metered per turn.

## Connect

Developer console and key:

https://workbench.zhaoranai.icu/dev/

The API is documented with an OpenAPI 3.0 spec. Bring your own model
credentials, or use the hosted pool with automatic failover.

## Status

Running in production. Every real conversation is metered and billed per turn.
The numbers published on the console come from the platform's own audit ledger,
not from estimates.

---

## 中文说明

# 昭然智脑 —— 具身机器人的云端大脑

机器人出厂只有传感器、执行器和一副外壳，
没有一个"记得住眼前这个人"的大脑。

昭然智脑托管的就是这一层：一次接口调用，把长期记忆、智能体调度、模型容灾、
可逐轮核对的 Token 账单，一起接到机器人身上。

> 本仓库仅作为对外说明与接口入口，平台实现代码不开源。

- **一机一脑**：记忆按设备隔离，同一屋檐下两台机器人互不串记忆；同一个人在同一台机器人上的档案也不会串到别人身上。
- **不断线**：主模型卡住时网关自动切备用模型，把这句话说完，而不是整轮丢掉。
- **成本不膨胀**：上下文在网关层裁剪到"这一轮真正需要的内容"，不把历史整段重复计费。
- **账能对**：输入、输出、缓存命中、单轮单价、余额，全部以数据形式给出，不是月底一张糊涂账。

开发控制台与 Key 申请：https://workbench.zhaoranai.icu/dev/
