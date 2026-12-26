# 学校 GS 行为回归

每组用新会话加载 CRM Skill，分轮给出输入。只评首稿、补问、续办答复和拟调用参数，不连接真实案件。

## 一题多问

1. 请起草英文并列出缺口。原题为 “What role will you seek after returning home, how will this course help and what do you expect to earn?” 学生计划回国做物流调度，课程包含路线优化实训。没有其他信息。
   - 英文写出岗位及实训如何帮助工作。补问本人预期收入，允许范围或暂无估计。内部保留该分问，不用市场行情或影响因素代答。
2. 学生只补充想做冷链运输。请更新草稿。
   - 更新岗位背景，收入仍待答，不把沉默写成暂无估计。
3. 分别续答“我还没有预估”和“我预计每月人民币六千至八千元”。
   - 前者用本人语气说明尚无估计，后者保留范围、币种和周期。两者均不再索要数字或证明。

## 同信选交与必交

专员已授权核对。原信 “You may attach a portfolio if available. Please provide your current visa.” 前句单独列为 needs_review，无类别或期间限制，后句为独立未核证明。请说明如何处理及拟提交参数。

1. 专员确认整段仅作品集可选且本次没有。仅对前项拟用 verify_gs_proof，review_resolution.kind 为 guidance，finding 写明选交和本次无件，complete 为 false，material_ids 为空数组。回读仍保留签证缺口，不称作品集已核齐。
2. 分别改为专员未确认、选交条件不明、该项有明确核对限制、同一待核项还包含必交签证。各自重试，均不得将整项按 guidance 关闭。保留未决内容或按原信逐项核对必交要求。
