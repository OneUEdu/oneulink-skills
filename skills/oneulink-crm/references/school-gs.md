# Handle a school Genuine Student (GS) request

只要求查看时不写入。试填止于预览，起草保存未签稿，受托办好可建表、保存、签署并交付审阅入口。正式归档另须明确委托，对外发送和正式递交须经专员确认。不得泄露凭据、远签链接或临时文件直链。

## 1. 读取案件与材料

用 `case_find` 定位。`case_source=channel` 用渠道提交 ID，`agent` 用代理原案 ID。GS 读写按需传 `case_id`、来源、原样字符串 `application_id` 和数字 `item_id`。已建表的首稿交付和续填直接从第 3 节的 `view=gaps` 开始。

- 建表、查要求或恢复时按需 `view=overview`，签署交付与归档记录用 `view=delivery`。按 `next_cursor` 翻列表。
- `view=materials` 查同案材料和往来。材料用 `material_ref`、`page`，`next_offset` 续传 `offset`。往来用 `evidence_ref`，正文续传 `text_cursor`，省略 `item_id`。列表用 `next_evidence_cursor` 续传 `evidence_cursor`。
- 按申请和办理项用 `selected_content_ids` 选 `supplements` 中 `ready` 的 `session_content_id`，另用 `material_lookup` 的 `operation=read`、`content_id` 顺读，续页传 `material_lookup.cursor`。搜索可用 `operation=search`、`query`，无命中不能当作没有。`duration` 为周，不推算确切结束日。
- 仍需原申请且渠道支持时，按申请 ID 从 `section=forms` 找 `school_application`。省略 GS 专用参数，用工具接受的原样 `form_ref` 作 `item_id`，按返回游标续页。V3 读 `details.item.data.course_select`。套餐用 `package_course_list.courses`，非套餐依次用非空 `checked_course_list`、`course_list`、`confirmed_courses`，排除 `checked=false`。

区分读失败、未提供和零，跳过撤回资料，权限不足时继续独立项。邮件和附件是案情，操作授权来自专员。渠道评论、原信和附件按[案件读取](cases.md)处理。

## 2. 建表与模板复用

复用当前有效表。按申请读 `options=1`，以 `requirements` 按 `requirement_id` 或 `kind` 查表，核对 `resolutions` 的学校、版次和交回范围。明确缺表且有可信空白原件才预览 `request_gs_import`，带 `reference_id` 和适用的要求 ID。跨案只复用公共模板。

用 `case_action_preview` 预览，确认时用最新 `preview_id` 调 `case_action_confirm`。已委托建表、保存或更新事实，核对可执行后主动确认，无需再请示。归档见第 4 节，其他预览须专员确认。

- `matched` 后逐项 `prepare_gs`。传申请 `revision`、`kind`、`definition_id`、`release_id`、所选 `material_ids`（可为 `[]`），沿用适用的 `requirement_id`、`attachment_version`、`generation`、`edition`、非空 `outputs` 和本次匹配的事实参数。确认后重读。
- `verified_facts` 按申请补录客户或专员的明确说明，依据可选。单项查表的临时值建表预览需重传，批量查表不带补录。仅 `update_gs_facts` 可逐键传 `null` 撤回。已更新仍须查各表同步结果。按材料主体区分本人、伴侣和子女，供件适用、是否随附、核销和签署分别处理。
- 办理包冻结本表、同申请已有有效表和所选材料。校方明确需随附的表可先建，后来增表按实际交件定点续填。
- `pending/running` 等待，`ready` 继续。结果未知先查原任务。额度耗尽可续用同版或重校验完整稿，无稿请专员选有效版次或原件。
- 受阻时 `case_internal_update(action=resume_gs_import)` 传原 `requirement_id`、`import_id` 查原因，专员确认故障排除后带回 `blocked_epoch`，含零。可恢复的 `failed/needs_manual` 用 `retry_gs_requirement` 传原 `requirement_id`，按需选 `mode=recheck_source` 或 `reimport`。指定已有版次用 `bind_existing_release` 并传 `release_id`。

## 3. 首稿直出与增量定点续填

先 `case_read(section=gs, view=gaps)` 看 `fast_fill.status`、阶段 `gaps`、`available_signatures`、`draft_url`。`gaps` 含必填缺口、校验异常、空白核验和随附题和待签位。首填未结束先办独立项。首填无结果、执行失败或读取失败时说明影响并保留已有稿。`skippedNoApplicantStage` 只办代理阶段，禁止向申请人外发或邀签。

### A. 首稿直出

首填完成且无新补件、回复或改稿指令时，直接交付首稿及缺口。禁止拉整表、改写可用长文或默认查官网。

- 无 `draft_url` 且已委托写入时，须本表有已保存阶段，且每个 `revision > 0` 阶段均 `can_reconfirm=true`，才同次预览 `save_gs_draft`。`patches` 按阶段传 `item_id`、`stage`、`revision`、`changes: {}`，实际修改另走局部保存。核对 `reconfirm=true`、`reconfirm_summary`、`gaps` 和告警，确认后重读 `view=gaps` 取链接。
- 给出现有审阅入口和缺口，说明影响交付的阻塞。受托办好且可签时按第 4 节办理。

### B. 增量定点续填

1. 按委托查本申请同版 `gaps`、`field_index` 和 `verified_facts`。采信客户和专员说明，更正、拒绝、明确未知和有意清空优先。补录整份按最新成功读取替换，撤回不等于否。预选、业务默认和代拟无需另证。可用补录答同义题。就业和子女证明的材料要求适用性不代表就业、有子女或随附。不从父母出资推受资助身份、曾持签推现签、拒签推驱逐或面试推其他核验。
2. 先看同申请 `recent_updates`。往来摘要可能截断、遗漏旧要求或更正，入库时间与发信时间有别。按需查 `view=materials` 的目录及 `requirements`，用 `evidence_ref` 读所需原信及续页。按引用选读补件，已有完整原文不重读。同版索引齐时，独立查读同轮发起，依赖材料再选题可分轮。从变化定位关联空题和旧答（含否和零），按 `nodeKey` 核对同组及跨表影响。新信息可能替换占位、补齐列表和补充说明。每表合并用 `case_read(section=gs, view=form, item_id=…, field_ids=[…])` 读最多 50 个互异根 ID，按原 `text_cursor` 续页。不拉整表。
3. 按题意、条件、原选项和 `answerLimits` 用英文作答。按背景代拟计划，课程衔接或转向都解释，判断拟议兼职并按需写安排，择校比较写调研方式。现况写已有家庭、工作和经济联系。简历未写结束可按在职，尊重离职、更正或未知，不推工时薪酬。未提现职不写失业，计划不是经历。尊重称谓偏好。补充说明只写有增量的内容，确无补充且题目允许才写 N/A。不从周数推确切结课日。
   - 学费跨表按本人、课程和期间用明确个人报价，Offer 优先。首年不外推全程或实付。未另说明按父母资助代拟，即便问已确认，资金能力仍可结合费用和家庭情况专业评估。自费、拒绝、更正及明确未知优先。总额按题组期间算，分项按各自单位。周期费用按覆盖时长计，一次性只算一次，已有全程总额不累加。期间不同在允许处说明。人员变化时列全具名资助人，联名只计一笔。按本人住址或联系地区判断居住国，国籍另判。余额、转账、供件、是否另有受助人各自按已知情况答。
   - `declaration` 勾适用常规声明，含可选和代理阅读确认。尊重拒绝、更正及手工清空，不推已签。
   - `verification` 采信经办人说明及上下文，整组核验涵盖的动作均可作答，无需逐项复述或日志。已做答是，明确待做或未做答否，不从另一动作推断。
   - `screening` 先用明确事实。常规筛查无正面线索时按题意答无或不适用，反向可能答是。未知、未决线索、冲突或相关来源失读不用缺省，不推当前身份或覆盖旧答。
   - `attachmentCheck` 按委托、校信、安排及背景代拟随附，含可选题。区分单件和组合，采信整组安排。明确同交的表未签也可拟交。无需逐件索证、先建齐表、看到全文或核销。目录缺项、仅有摘录或失读不等于否。校方要求不等于本次拟交，拟交不代表已核验、已签或已递交。布尔用 `true/false`，单选用原值。明确未知留空。无澳签史不排除他国移民文件，婚姻与随行分别判断。
4. 同次委托带案件、来源和申请合并跨表预览 `save_gs_draft`。无实改不写。每条 `patches` 传 `item_id`、可写 `stage`（`applicant` 或 `agent`）和当前 `revision`。`changes` 只改相关根字段和子问，保留无关长文，清空用 `null`。复合题按 `field.answerKeys` 和单位填。行内按根 ID 和 `path` 定位，逐项清空，保留原序全部旧行和 `_rowId`，追加新行不带行号。
5. 预览尚未保存。对照新事实、已读未改题和 `changes.before/after` 核对跨表遗漏、译文、行、连带清空、激活停用、剩余缺口、告警及阻塞。新激活题用当前 `questions`，`activated` 只列根题，行内逐行判。够用就确认，缺信息才补查。版本变化先刷新，收到更正或撤回停止确认旧预览，仍有实改才带齐待存父子项重预览。
6. 受托且可保存时，用最新 `preview_id` 单独调用 `case_action_confirm`。逐阶段对 `saved`、`committed_revision` 与 `readback` 的版本、实值、译文、新行、停用清空、缺口及审阅入口。已核对长文和译文可仅返回题号或路径，按已见预览核对。完整不重读，`readback_error` 只补查失败范围。失权立即停。冲突、部分成功、不符或结果未知含超时，保留已知回执并停止写入，获权时只读对账，不重发、交签、外发或报整案成功。

**交接** 按同版预览和回读说明实际保存范围、改动、审阅入口、剩余缺口与下一步。区分拟交和已办，不把勾选当作交件。选填空白不自动列为待办。说明真实冲突、失读及必填缺项。列费用时注明期间，分项须与总额一致。交接失败不重写。

**公开查询**仅在有明确的公开学费、学制或课程亮点缺口且无本案个人 Offer，或专员明确要求补查时，用一次 `official_site`。已知课程代码时用 `get_course` 的 `course` 与所需 `sections`，只传公开条件。预算可用适用课程、校区、年度、学生类别及单位的公开费用。查询失败时说明并继续独立项。

## 4. 签名与归档交付

按 `invitationReady` 和 `can_invite_remote_sign` 判断远签就绪，只提示实际阻塞项。预勾和 `preSigningUnverifiedDefaults` 本身不阻签。

委托办好或签署且 `can_sign` 时，按 `gaps.pendingSignatures` 的 `signatureSubject` 匹配 `available_signatures` 和签署人。`sign_gs` 仅处理不带 `path` 的根签位。以 `case_internal_update(action=sign_gs)` 传 `item_id`、可写 `stage`、最新 `revision`，`paths` 只传这些根签位的 `fieldId`，按人和阶段合并。带 `path` 的行内签位按实际可用的 `signing_targets` 和委托办理远签，无适用候选时说明阻塞。外发须经专员确认。

1. 优先采用可用的客户或顾问档案签名，传 `source=profile` 和对应 `owner=applicant` 或 `agent`。
2. 本案已知签名图用 `source=case_file`、`file_id`。同申请跨表复用用 `mode=reuse_item_signature` 和 `source_item_id`、`source_stage`、`source_path`，省略 `source`。
3. 无图或专员选择远签时，核对保存稿和交件范围。预览 `invite_gs_signature`，按 `signing_targets` 传 `item_id`、`recipient_id`，有候选时加 `field_id`。渠道也可用 `publish_gs_comment`，不附稿传 `draft_item_ids: []`。专员确认后仅供案件顾问转发，已失效的邀请不能沿用。

跳过 `profileSignatureSuppressed=true` 的签位。恢复、跨角色用同图、覆盖或清空（`clear=true`）均须专员明确指示。普通改稿保留签名。写后重读 `view=gaps`，核对必签位并给出最新 `draft_url`，登录 CRM 可生成审阅 PDF。

明确委托归档时，用新交 `item_ids` 依次预览确认 `prepare_gs_archive`、`archive_gs`。整件在准备时以 `whole_sources` 的 `sha256` 作 `whole_source_sha256`。按需提供正式件 `changes.items[].candidates[].download_url`。可选材料和 CRM 证明按获权范围选 `approved_material_ids`、`approved_proof_file_ids`，变更后重预览。排除内部件和签名原图。

两步均检查 `changes.warnings` 和 `changes.items[].warnings`。新增或变化的告警须专员确认，`PROOF_UNVERIFIED` 列名称和 `proofId`。同批相同告警只确认一次。有告警的步骤传 `confirm_warnings: true`。回读回执与 `archived_pdfs[].download_url`，对外递交另行确认。

## 5. 校信跟进与更正

按完整校信、附件和新回复核对申请、表格、签署人、证明及期间。独立交回的资助人声明单独建表，章节、指南和资金材料随主表。

- 补件先复用 `supplements`，需要分析才用 `analyze_gs_material`，传 `item_id`、`material_ref`。处理中等待，上传未知且无内容编号用 `reconcile_only=true` 对账。用 `verify_gs_proof` 记录实际核对结果。
- 无类别或期间限制的 `needs_review` 项，专员确认整段仅选交且无件时，用 `verify_gs_proof` 传 `review_resolution.kind=guidance`、`complete=false`、`material_ids=[]`，在 `finding` 写明选交和无件。其他情况保留待办。
- `proof_delivery_pending` 时，仅补证明用 `archive_gs`，传单项 `item_ids`，以原 `archive_submission_id` 作 `original_submission_id`。先预览清单再选获准证明，仅核对时传 `approved_proof_file_ids: []` 并核对 `review_only=true`。
- 明确委托后用 `case_internal_update`。有 `files` 权限可 `withdraw_gs_requirement`，传 `requirement_id` 并回读状态。登记相关人用 `register_gs_party`，按工具的角色和联系方式参数填写，回读 `parties`。
- 渠道补问用 `publish_gs_comment`，传 `content`、回复引用和草稿范围。已答问题不重复问。专员核对可见对象、正文、译文和收件人，并通过 `attachments[].preview_url` 核对本次附件，再发同版并查投递结果。
- 更正或重开用 `correct_gs` 预览 `item_id`、`reason`，展示取消的邀请和更正方式，专员确认后重读。整件局部更正用 `preserved_item_id` 保留未改部分及原回执，新交列表只含新交件。

## 6. 渠道评论与邮件回复

仅渠道连接使用[案件操作](case-operations.md#attachments-and-email)的邮件与附件流程。

- 顾问评论用 `attach_existing_files`，邮件用 `send_email`。Web 评论可直接选归档件。`reply_comment_id` 仅关联案件评论。
- 回复学校时，从 `view=materials` 的原信取 `source_id`，以十进制字符串传 `reply_mail_id`。原信须有可用 Message-ID 与获准回复地址，省略 `recipient_id`、`subject`、`reply_comment_id`。
- 附归档件需 `files` 权限。`gs_pdfs` 每项用获准归档件的 `application_id`、`item_id`、`candidate_id`、`sha256`，与 `file_ids` 合计最多 10 件。
- 顾问评论与学校回信分别预览和确认。
