# Changelog

## v1.1 - 2026-05-23

修改文件：
- `SKILL.md`
- `CHANGELOG.md`
- `references/clarification-output.md`
- `references/output-contract.md`
- `references/sales-brief-output.md`
- `references/company-sales-sop.md`

修改原因：
- 用户明确了真实业务流程：销售先接客户需求，AI 先判断信息是否完整；信息不足时不假设、直接补问；信息完整后生成旅游产品，并同时输出客户版产品和销售讲解方案。

主要改动：
- 将总控 skill 从“销售阶段路由器”重写为“接单出方案助手”。
- 新增 3 状态状态机：`need_clarification`、`ready_for_product_generation`、`product_generated`。
- 把“先补问、后生成”写成硬规则，避免信息不足时直接编产品。
- 将最终输出重构成双结果：给客户看的旅游产品 + 给销售讲解和推进的销售方案。
- 新增补问输出模板和销售讲解方案输出模板。
- 明确销售总控的 CSV / Excel 知识输入默认沿用 `travel-product-creator` 的 canonical schema 和 adapter 规则。

## v1.2 - 2026-05-23

修改文件：
- `SKILL.md`
- `CHANGELOG.md`
- `references/output-contract.md`
- `references/clarification-output.md`
- `references/company-sales-sop.md`

修改原因：
- 修正总控 skill 里“过度补问”“状态 B 对外输出不清”“多渠道适配不足”的问题。

主要改动：
- 将字段检查拆成“硬门槛字段”和“强建议字段”，避免因偏好或限制缺失而卡住首版方案生成。
- 把 `ready_for_product_generation` 明确为内部过渡态，默认不单独对外返回。
- 新增渠道适配规则，区分微信、电话、门店、朋友圈私聊和转介绍场景的表达方式。
- 补充澄清模式规则：只缺强建议字段时允许先生成首版方案，并在销售讲解方案中提示后续确认。

## v1.3 - 2026-05-23

修改文件：
- `SKILL.md`
- `CHANGELOG.md`
- `references/output-contract.md`
- `references/clarification-output.md`
- `references/sales-brief-output.md`

修改原因：
- 继续收紧总控 skill 的尾部规则，避免状态 B 被误当成默认成品输出，并把“待二次确认项”真正落进销售讲解方案模板。

主要改动：
- 将状态 B 明确为“可选过渡态”，只在用户或销售明确要求先看判断时单独输出。
- 在输出契约里禁止把状态 B 当成默认最终结果。
- 在销售讲解方案模板中新增“待二次确认项”，承接强建议字段缺失时的后续确认要求。
- 修复补问模板里重复出现的“预算范围”字段。

## v1.0 - 2026-05-23

修改文件：
- `SKILL.md`
- `CHANGELOG.md`
- `references/stage-routing.md`
- `references/output-contract.md`
- `references/customer-profile-map.md`
- `references/company-sales-sop.md`

修改原因：
- 用户需要一个独立的新 skill，专门给旅游公司销售员使用，作为产品供给层和成交对话层之间的总控入口。

主要改动：
- 新建 `travel-sales-command-center`，定位为销售阶段识别、路由和统一输出的总控 skill。
- 固定 5 个销售阶段与 4 段路由，避免销售场景下一上来就做完整产品设计或直接硬回客户。
- 固定 5 段输出结构，保证销售每次都拿到一致的诊断、主话术、备选回复和推进动作。
- 新增 4 份轻量 reference，定义阶段路由、输出契约、客群映射和公司销售护栏。
- 明确复用边界：产品层复用 `travel-product-creator`，成交层复用 `travel-selling-guru`，微信首发降级调用 `travel-sales-first-touch`。
