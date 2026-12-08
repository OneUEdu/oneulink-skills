# OneULink CRM 技能维护约定

- `skills/oneulink-crm/` 是内部顾问和 AI 使用 CRM MCP 的技能源。只描述当前工具公开的能力。正交字段和工具契约以 `oneu-link-front/services/crm-mcp` 及 `oneu_connect`、`oneuedu-v2` 的 `resources/orthogonal-pricing/schemas/write-payload.schema.json` 为准。
- `SKILL.md` 指向 `references/courses.md#structured-pricing-workflow` 的单一录入流程。按读来源、定位学校和课年、拆分资料、匹配已有记录、预览并写入、回读核对组织。具体字段约定放 `references/orthogonal-pricing.md`，付款、优惠或反馈参考文档复用该流程。
- 正交收费按修读方案、年度规格、收费、优惠、付款清单分别维护。避免自建院校玩法枚举或另写旧班次入口。纯非收费说明走学校档案或课程说明。删除操作留在 Web CRM。费用、优惠、备注和译文禁止写入 B2B 代理返佣。
- 主列填英文原文，三语译文使用 `extraAttrs.i18n`，自定义公开条款使用 `extraAttrs.public_items`。保留数字与 ISO 币种，只提交写入 Schema 允许的字段，禁止向 `scopeAttrs` 塞入译文或公开条款。
- 三条或更多收费走批导预览。顾问确认后凭同一批数据和 `previewDigest` 正式写入并回读，不循环调用单条工具绕过。首次仅录奖学金直接调用优惠工具。
