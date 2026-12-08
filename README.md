# Industry-Paper-Daily

每天读一篇行业论文，用大白话讲透。给想入门的人，也给想快速跟上的人。

One industry paper a day, explained in plain language — for people who want to actually understand papers, not just cite them.

## 每篇怎么读

每篇笔记固定五段，读完不超过 3 分钟：

1. **一句话** — 这篇论文到底说了什么
2. **解决什么问题** — 不看这篇的话，为什么这事难
3. **方法翻成人话** — 核心思路，不堆术语
4. **关键数字** — 结果里最值得记住的 2–3 个
5. **跟我们有什么关系** — 对数据中心、AI 工程、生意的真实启发

## 索引

| 日期 | 论文 | 一句话 |
|---|---|---|
| 2026-10-01 | DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving | DistServe 把大模型的 prefill 和 decoding 拆到不同 GPU 上，让“读题”和“逐字答题”各自用最合适的资源配方。 |
| 2026-10-20 | An aging-sensitive secreted phospholipase confers neuroprotection and cognitive resilience | Pla2g2f 随衰老在海马升高：小鼠敲掉它记忆变差、调高它变好，人脑韧性个体中活性最高——大脑自带的认知韧性开关，目前仍是临床前证据。 |
| 2026-10-27 | Ultrafast single-qubit gates through multi-photon transition removal | 6.8 纳秒的单比特门也能把泄漏压到 2×10⁻⁵ 以下：真正的拦路虎是以前被忽略的多光子跃迁（0→2、1→3），把脉冲频谱在跃迁频率处挖掉凹口就能压住；目前仅单个比特验证。 |
| 2026-11-03 | Hexafluoroethane purification via molecular sieving in a molecule-trap metal-organic framework | 只改配体上一个原子（氧换硫），MOF 孔道收窄成 4.2 Å 沙漏瓶颈：杂质被吸附、C2F6 被挡在外面，穿流直接拿到 99.98% 以上纯度；目前只到 10 克放大。 |
| 2026-11-17 | Programmable design of functional proteins from natural language | Pinal 用自然语言描述直接生成候选蛋白序列与结构：四类蛋白湿实验都测到预期功能，H 蛋白未优化即把二氧化碳固定通路产量提到天然版 1.7 倍，但命中率仍靠筛。 |
| 2026-11-24 | Assessing the carbon emissions and energy consumption of US hyperscale data centres | 403 座美国超大数据中心逐座建账：一年用电 68–99 TWh（中央约 82 TWh、约占全美 1.8%）、排放 21–31 百万吨；按正式版归因口径，其电量加权碳强度 314 gCO₂/kWh 略低于全国平均 348，问题在总量增速不在单度电更脏。 |
| 2026-12-01 | Data centres asymmetrically exacerbate energy burdens through wholesale price increases and regressive grid cost shifting | 数据中心扩张的账不只记在自己电费单上：最受影响枢纽批发价累计涨超 10%，2025 年相关输电成本约 82.5 亿美元它只付约 38%、居民分摊中位数 47%，农村与最低收入家庭负担涨得最狠。 |
| 2026-12-08 | Trading Delay for Discounts: Joint Contract and Energy Management for AI Data Centers | 让用户按等待上限分档自选折扣合同，再把能等的活排到电便宜、峰不紧的时段：仿真里小时利润比一刀切「等 24 小时换 5 折」高 4.49%–28.63%；但只是预印本仿真、没有真实数据中心实测。 |
| 2026-11-17 | Programmable design of functional proteins from natural language | Pinal 用一句自然语言功能描述直接生成候选蛋白：四类任务都测到预期功能，设计的 H 蛋白未做迭代优化就把二氧化碳固定通路产物提到天然版 1.7 倍；但荧光一路 29 测 1 中，它仍是命中靠筛的候选生成器。 |

## 声明

本仓所有笔记均为本人独立撰写，仅作学习与研究分享，不涉及任何雇主或客户的信息、代码与资源。

All notes here are my own writing, for learning and research sharing only. Nothing here involves any employer or client information, code, or resources.

📣 Telegram 频道：https://t.me/EzraZhao777（各平台的更新都同步到这里）
