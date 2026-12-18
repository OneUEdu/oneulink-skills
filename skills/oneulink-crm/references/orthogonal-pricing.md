# 正交收费字段和异常处理

录入顺序见[课程收费流程](courses.md#structured-pricing-workflow)。工具发现和实时校验以当前 CRM MCP 为准。Schema 由 `oneu_connect` 和 `oneuedu-v2` 的 `resources/orthogonal-pricing/schemas/write-payload.schema.json` 维护。

## 计费字段

| 情况 | 字段与口径 |
| --- | --- |
| 金额有币种及精确单位 | `amountMinor` 等金额字段按 ISO 4217 最小货币单位传整数。AUD 1.00 为 100，VND 1 为 1。数值未知时保留原文金额，不填 0。 |
| 每周收费、每科收费、封顶、按家庭收费 | 计费单位用 `billingUnit`，封顶用 `capMinor`，校方金额表述用 `amountDisplay`，适用条件用 `scopeAttrs`。只在金额明确且范围完整时用 `projectionMode: "standard"`。待核、估计或开放条件用默认 `display_only`，不进入年费预算或自动付款分摊。 |
| 后端可用于计算的计费单位 | 整门课程 `course_total`、每学年 `per_year`、首学年 `first_year`、每学期 `per_term`、每周 `per_week`、按学分 `per_credits`、一次性 `one_time`。对每科等其他校方单位保留实际口径，使用 `display_only`，不把其换成可计算的其他单位。 |
| 优惠百分比与固定额 | 百分比用 `valueUnit: "bps"`，15% 传 1500。固定金额用 `valueUnit: "minor"`。保留优惠的目标费项和范围。 |
| 付款清单 | 只填已核对的期次、触发条件和范围。[核对首付和分期](course-arrangements.md#verify-a-first-payment)时保留方案、适用人群、校区、实际开课日、收费键和入学方式。清单一行付款或分期小计不替代基本学费。旧课年回看[付款字段含义](course-arrangements.md#optional-payment-plans)。 |

## 中小学开放入学年级

用年度规格的 `extraAttrs.open_entry_years` 列出学校实际开放入学的年级。传 0 到 12 的整数数组，Reception 为 `0`。例如只开放 7、8、10 年级时填 `[7, 8, 10]`。课程覆盖年级的上下限仍用 `yearLevelMin` 和 `yearLevelMax` 表达。

先读 `study_options_get` 返回的当前年度规格和集合 `revision`。`extraAttrs` 提交时会替换普通扩展属性，所以更新开放年级时要保留同一年度已有的其他业务属性，如 `campus_intakes`、`is_coe_eligible`。已有译文 `i18n` 和公开条款 `public_items` 无需改动时可以省略，由服务器保留。需要编辑它们时，按下节准备可写内容，省略服务端生成的 `_h`、`_lh`、`_vh`、`_source` 和 `_sources`。

只改开放年级时省略 `projectionMode` 和其他年度字段。写入后回读同一年度，确认开放年级已更新，投影模式与相关扩展属性仍符合原记录。已有有效的公开 `admission_entries` 时，报价资格优先按这些招生条目核对年级、受众和入学批次。

## 三语原文与自定义公开条款

可翻译的主列写英文原文。表单、MCP 或 API 发现中文主列时会拒收，应更正主列，再把简体和繁体放到 `extraAttrs.i18n`。译文字段使用数据库列名。按各表实际字段填写：

- 修读方案：`name`。
- 年度规格：`duration_display`、`entry_summary`、`entry_requirements_raw`、`public_note`。
- 收费：`fee_name`、`amount_display`、`included_items`（源文与译文等长）、`raw_excerpt`、`public_note`。
- 优惠：`value_display`、`conditions_raw`、`public_note`。
- 人工付款：`plan_name`、`public_note`、`payments_json` 的文本叶子。只译名称、备注、各期标题、到期文字、费项名称和备选方案的对应文本，不传金额、单位或期次属性。

例如，金额原文是 `AUD 15 per week, capped at AUD 450`：

```json
{
  "i18n": {
    "amount_display": {
      "zh-CN": "每周 AUD 15，封顶 AUD 450",
      "zh-TW": "每週 AUD 15，上限 AUD 450"
    }
  },
  "public_items": [
    {
      "key": "billing_basis",
      "label": { "en-US": "Billing basis", "zh-CN": "计费口径", "zh-TW": "計費口徑" },
      "value": { "en-US": "Per family per year", "zh-CN": "按家庭每年收取", "zh-TW": "按家庭每年收取" }
    }
  ]
}
```

`public_items` 每条都需要 `label.en-US` 与 `value.en-US`，可选简体、繁体和无空白的 `key`，最多 20 条。开放公开条款只挂到直接适用的当前记录。保留原文数字、ISO 币种以及适用条件，译文用对应语种，如周／週、悉尼／雪梨、封顶／上限、兄弟姐妹／兄弟姊妹、营地／營隊。没有可核验的译文时可省略，官网依次读取有效的同语种直译、已有同语种译文、英文原文。严禁在 `scopeAttrs` 内传 `i18n` 或 `public_items`。不要把内部备注、代理返佣、来源可见性或币种写进翻译对象。服务器生成来源和校验信息，保存请求只传原文与译文文本。

普通更新省略已有译文即可保留与原文一致的部分。修改英文时同时提交需要替换的可靠译文。读回已有条款后，只在确需更新时传完整 `public_items` 列表，保留其他条款。显式传空列表会清除本记录全部公开条款。

## 排障

- 收费预览返回 `previewDigest`，摘要含 `downgradeReasons`。提交同一学校、同一集合版本、相同整批收费和完整年度规格。至少五条正式写入必须回传凭据，三、四条也按录入流程回传。凭据过期或任一项改变时重新预览，不改走单条工具。
- 版本冲突时重读受影响集合、比较差异并刷新预览。课程或学校定位不唯一、来源与现值有冲突或无法确认金额时，说明具体差异及仍需核对的范围。
- 读回结果仍无目标语言、工具没开放或没有权限时，报告实际缺口。保存成功仅代表 CRM 写入完成，官网三语展示需单独回读核验。
