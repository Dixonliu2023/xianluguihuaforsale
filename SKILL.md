---
name: travel-sales-command-center
description: Use when a travel salesperson receives a customer request and needs AI to first clarify missing requirements, then generate a customer-facing travel product plus a salesperson-facing explanation and follow-up plan.
---

# 旅游销售接单出方案助手

## Overview

这个 skill 是给旅游公司销售员用的接单总控入口。

它的真实业务目标不是泛泛做销售，而是完成这条链路：

1. 接住客户需求
2. 判断信息是否足够
3. 不足时先补问，不假设
4. 信息完整后生成旅游产品
5. 同时输出客户版产品和销售讲解方案

固定分工：

- `travel-product-creator` 负责产品生成层
- `travel-selling-guru` 负责销售讲解与顾虑处理层
- `travel-sales-command-center` 负责需求澄清、路由判断和双输出整合

---

## When to Use

Use this skill when the user needs to:

- 把客户需求变成可执行的产品生成任务
- 判断客户信息是否完整
- 在信息不足时先向销售发出补问清单
- 在信息完整后输出一份给客户看的旅游产品
- 同时输出一份给销售讲解和推进的销售方案

Do not use this skill when the task is only to:

- 从零做内部产品设计文档
- 只做深度异议处理
- 只写第一条微信首发文案
- 做真实报价、库存确认、签证承诺或保险承诺

---

## Core Rule

凡是影响产品设计的关键信息缺失时：

- 不允许假设
- 不允许直接生成完整产品
- 必须先输出补问清单

只有在关键信息足够时，才进入产品生成。

---

## Input Interface

统一按下面这个对象理解任务：

```yaml
sales_task:
  customer_message: ""
  channel: 微信 | 电话 | 门店 | 朋友圈私聊 | 转介绍
  goal: ""
  attached_materials:
    - 行程
    - 海报文案
    - 报价说明
    - 客户聊天记录
  customer_profile:
    departure_city: ""
    travel_dates: ""
    duration_days: ""
    travelers: ""
    audience_type: ""
    budget_band: ""
    destination_preference: ""
    preferences: []
    restrictions: []
    concerns: []
```

如果用户没有明确按这个结构输入，先把已有信息映射进去。

---

## Required Fields For Product Generation

进入产品生成前，先分成两类字段检查：

### 硬门槛字段

这些字段缺失时，不允许直接生成完整产品：

- `departure_city`
- `travel_dates`
- `duration_days`
- `travelers`
- `audience_type`
- `budget_band`
- `destination_preference` 或 “需要推荐方向”

### 强建议字段

这些字段缺失时，允许生成首版方案，但必须标记为待确认：

- `preferences`
- `restrictions`
- `concerns`

规则：

- 缺硬门槛字段 -> 进入澄清模式
- 只缺强建议字段 -> 可以生成首版方案，但要在销售讲解方案里提示后续确认

---

## State Machine

这个 skill 只允许 3 种状态：

### 1. `need_clarification`

适用：

- 客户信息不足
- 有明显歧义
- 缺少会直接影响产品设计的字段

输出：

- 需求判断
- 已知信息
- 缺失信息
- 补问清单

### 2. `ready_for_product_generation`

适用：

- 关键信息已经足够
- 可以安全进入产品生成

说明：

- 这是内部过渡状态，不是默认对外终态
- 只有在用户明确要求“先看生成前判断”时，才单独输出这一层
- 默认应继续进入产品生成和销售讲解输出

### 3. `product_generated`

适用：

- 已经完成产品生成

输出：

- 客户版旅游产品
- 销售讲解方案
- 下一步推进建议

---

## Workflow

固定按这 5 步执行：

1. 解析客户需求
2. 检查关键信息是否完整
3. 如果不完整，输出补问清单并停止产品生成
4. 如果完整，调用产品层生成旅游产品
5. 结合产品结果生成销售讲解方案

---

## Clarification Layer

当状态是 `need_clarification` 时，必须先输出补问清单。

补问目标：

- 让销售补齐能影响产品设计的关键字段
- 问题尽量短、销售容易直接复制或转述
- 不要一次问太散

详细结构见：

- `references/clarification-output.md`

---

## Product Generation Layer

当状态是 `ready_for_product_generation` 时：

- 先整理需求摘要
- 再调用 `travel-product-creator` 的产品思路
- 生成客户版旅游产品

如果产品知识来自 CSV / Excel：

- 不重新定义销售侧表结构
- 直接沿用 `travel-product-creator` 的 CSV 规则
- 先按产品层的 canonical schema 和 adapter 规范完成清洗与映射
- 再进入销售总控的“补问 -> 生成 -> 讲解方案”流程

这里优先复用：

- 客户版行程结构
- 产品卖点提炼逻辑
- 客群 / 节奏 / 主题 / 体验价值框架
- `simple-itinerary` 和 `sales-pitch` 的表达方式
- `travel-product-creator/integrations/canonical-schema.md`
- `travel-product-creator/integrations/excel-adapter-spec.md`
- `travel-product-creator/integrations/field-mapping-examples.md`

---

## Sales Explanation Layer

当产品生成后，必须额外再产出一份给销售自己的讲解方案。

这份方案不是重复客户稿，而是回答：

- 这条产品主卖点是什么
- 为什么适合这位客户
- 哪些点适合先讲
- 哪些点不要硬讲
- 客户最可能问什么
- 下一步怎么推进

这里优先复用：

- `travel-selling-guru` 的顾虑识别
- 异议处理框架
- 微信销售语气
- 跟进与轻推进动作

详细结构见：

- `references/sales-brief-output.md`

---

## Output Contract

### 状态 A：信息不足

固定输出：

1. `需求判断`
2. `已知信息`
3. `缺失信息`
4. `补问清单`

### 状态 C：产品已生成

固定输出：

1. `客户版旅游产品`
2. `销售讲解方案`
3. `下一步推进建议`

状态 B 只在以下情况单独返回：

- 用户明确要求只先看生成前判断
- 销售自己想先确认方向，再决定是否立刻出产品

详细规则见：

- `references/output-contract.md`

---

## Routing Rules

### 优先走澄清模式

只要关键信息缺失，就先补问。

### 优先走产品生成

当信息完整，且用户目标是“出方案 / 做产品 / 给客户看”时，先走产品生成。

如果只缺 `preferences / restrictions / concerns` 这类强建议字段：

- 不要卡在反复补问
- 先生成首版产品
- 在销售讲解方案中明确“这些点还需要二次确认”

### 借力其他 skill

- 首发引子需求 -> `travel-sales-first-touch`
- 深度异议处理 -> `travel-selling-guru`
- 产品生成 -> `travel-product-creator`

---

## Guardrails

必须遵守：

- 不编造价格、库存、余位、涨价、客户评价、资质背书
- 不把未确认资源说成已确认
- 不把产品设计假设说成事实
- 不在信息不足时做过度具体承诺
- 不在缺关键字段时直接生成完整产品

统一风格：

- 先判断，再行动
- 客户版内容像成品，不像内部稿
- 销售版内容像讲解卡，不像散乱笔记
- 根据渠道调整表达方式

### 渠道适配

- `微信`：短句、可直接复制发送
- `电话`：输出更口语化的讲解顺序和简短表达，不要像消息文本
- `门店`：输出面对面讲解重点和展示顺序
- `朋友圈私聊`：先轻介绍，再引导进入一对一沟通
- `转介绍`：优先建立信任和适配感，避免强销售感

详细规则见：

- `references/company-sales-sop.md`

---

## Reference Index

- `references/clarification-output.md`
- `references/output-contract.md`
- `references/sales-brief-output.md`
- `references/customer-profile-map.md`
- `references/company-sales-sop.md`

外部复用参考：

- `travel-product-creator`
- `travel-selling-guru`
- `travel-sales-first-touch`

CSV / Excel 输入规范默认继承：

- `travel-product-creator/integrations/canonical-schema.md`
- `travel-product-creator/integrations/excel-adapter-spec.md`
- `travel-product-creator/integrations/field-mapping-examples.md`

---

## Maintenance Rule

- 每次调整状态机、输出结构、护栏或复用边界时，都同步更新 `CHANGELOG.md`
- 如果后面补更多客群或阶段模板，优先放到 `references/`
