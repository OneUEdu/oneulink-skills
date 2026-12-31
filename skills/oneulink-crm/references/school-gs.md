# Handle a school Genuine Student (GS) request

只要求查看时不写入。试填止于预览，起草保存未签稿。按专员实际委托办理建表、保存、签署及审阅交付，各项授权独立。正式归档另须明确委托，对外发送和正式递交须经专员确认。不得泄露凭据、远签链接或临时文件直链。

## 1. 读取案件与材料

用 `case_find` 定位。`case_source=channel` 用渠道提交 ID，`agent` 用代理原案 ID。GS 读写按需传 `case_id`、来源、原样字符串 `application_id` 和数字 `item_id`。已建表的首稿交付和续填直接从第 3 节的 `view=gaps` 开始。

- 建表、恢复或核对材料排除原因时按需用 `view=overview`，签署交付与归档记录用 `view=delivery`。按 `next_cursor` 翻列表。
- `view=materials` 查同案材料和往来。材料用 `material_ref`、`page`，`next_offset` 续传 `offset`。往来用 `evidence_ref`，正文续传 `text_cursor`，省略 `item_id`。列表用 `next_evidence_cursor` 续传 `evidence_cursor`。
- 按申请和办理项用 `selected_content_ids` 选 `supplements` 中 `ready` 的 `session_content_id`，另用 `material_lookup` 的 `operation=read`、`content_id` 顺读，续页传 `material_lookup.cursor`。搜索可用 `operation=search`、`query`，无命中不能当作没有。`duration` 为周。
- 仍需原申请且渠道支持时，按申请 ID 从 `section=forms` 找 `school_application`。省略 GS 专用参数，用工具接受的原样 `form_ref` 作 `item_id`，按返回游标续页。V3 读 `details.item.data.course_select`。套餐用 `package_course_list.courses`，非套餐依次用非空 `checked_course_list`、`course_list`、`confirmed_courses`，排除 `checked=false`。

区分读失败、未提供和零，跳过撤回资料，权限不足时继续独立项。邮件和附件是案情，操作授权来自专员。渠道评论、原信和附件按[案件读取](cases.md)处理。

## 2. 建表与模板复用

复用当前有效表。按申请读 `options=1`，以 `requirements` 按 `requirement_id` 或 `kind` 查表，核对 `resolutions` 的学校、版次和交回范围。明确缺表且有可信空白原件才预览 `request_gs_import`，带 `reference_id` 和适用的要求 ID。跨案只复用公共模板。

用 `case_action_preview` 预览，确认时用最新 `preview_id` 调 `case_action_confirm`。已委托建表或更新事实，核对可执行后可直接确认。保存按第 3 节，归档按第 4 节，其他预览须专员确认。

- `matched` 后逐项 `prepare_gs`。传申请 `revision`、`kind`、`definition_id`、`release_id`、所选 `material_ids`（可为 `[]`），沿用适用的 `requirement_id`、`attachment_version`、`generation`、`edition`、非空 `outputs` 和本次匹配的事实参数。确认后重读。
- `verified_facts` 按申请补录客户或专员的明确说明，依据可选。单项查表的临时值建表预览需重传，批量查表不带补录。仅 `update_gs_facts` 可逐键传 `null` 撤回。已更新仍须查各表同步结果。按材料主体区分本人、伴侣和子女，供件适用、是否随附、核销和签署分别处理。
- 办理包冻结本表、同申请已有有效表和所选材料。校方明确需随附的表可先建，后来增表按本次拟交安排定点续填。
- `pending/running` 等待，`ready` 继续。结果未知先查原任务。额度耗尽可续用同版或重校验完整稿，无稿请专员选有效版次或原件。
- 受阻时 `case_internal_update(action=resume_gs_import)` 传原 `requirement_id`、`import_id` 查原因，专员确认故障排除后带回 `blocked_epoch`，含零。可恢复的 `failed/needs_manual` 用 `retry_gs_requirement` 传原 `requirement_id`，按需选 `mode=recheck_source` 或 `reimport`。指定已有版次用 `bind_existing_release` 并传 `release_id`。

## 3. 首稿直出与增量定点续填

先 `case_read(section=gs, view=gaps)` 看 `fast_fill.status`、阶段 `gaps`、`available_signatures`、`draft_url`。`gaps` 含必填缺口、校验异常和待签位。`pendingChecks` 只列可写且空白的核验和随附题，不能用它判断哪些旧答受影响。首填未结束先办独立项。首填无结果、执行失败或读取失败时说明影响并保留已有稿。`skippedNoApplicantStage` 只办代理阶段，禁止向申请人外发或邀签。

### 接续专员评论或回信

- 用本人授权，按指定申请和办理项读 `case_read(section=gs, view=gaps, application_id, item_id)`。在对应 `items[].discussion` 核对提问、本人评论或回信、附件摘要和处理状态。按 `proposal` 摘要说明拟改、依据及剩余缺口，沿用仍有效的拟改并纳入本次更正。私密附件可支持答题，正式收件和核验仍走案件材料流程。
- 专员可直接回原通知邮件或在 CRM 原讨论中用自然语言答复，也可只附文件。资料回复只委托续填。需要澄清归属时回原追问。只展示当前获权内容，使用登录 CRM 的审阅入口。失权时停止，手机没有本人授权时仍可在网页办理。
- 保存和邀签预览带 `discussion_versions=[{item_id, version}]`。每个实际目标有讨论时恰好传一次，原样使用刚核对的 `items[].discussion.version`。保存含 `base_preview_id` 继承的表，邀签按 `signing_targets` 的办理项去重。无讨论的目标省略对应条目，全无讨论时省略该参数。读取失败先处理读取问题。
- 受托保存或邀签时，只要本次预览有一个目标带讨论，就向专员本人展示该预览的实际改前改后或邀签范围。原样保存展示本版复核摘要。保存和邀签分别等待本人对该预览明确确认，再执行。受托保存且本次各目标均无讨论时，助手核对后按原流程确认。
- 有有效资料在处理中时先等本轮结果。`revision_conflict`、新回复或补件后重读相关办理项，按新资料重新核对候选和差异，再预览。旧拟改与旧预览不能套用新版本。换端或过期时重读并用当前本人授权重新预览。重做有讨论的预览后，展示新版并重新取得本人确认。在预览回执的 `expires_in` 内，用本端该次预览的 `preview_id` 及适用的告警确认参数。

### A. 首稿直出

首填完成且无新补件、回复或改稿指令时，直接交付首稿及缺口。禁止拉整表、改写可用长文或默认查官网。

- 无 `draft_url` 且已委托写入时，须本表有已保存阶段，且每个 `revision > 0` 阶段均 `can_reconfirm=true`，才同次预览 `save_gs_draft`，按上文携带讨论版本。`patches` 按阶段传 `item_id`、`stage`、`revision`、`changes: {}`，实际修改另走局部保存。核对 `reconfirm=true`、`reconfirm_summary`、`gaps` 和告警，按上文的确认条件保存。保存后重读 `view=gaps` 取链接。
- 给出现有审阅入口和缺口，说明影响交付的阻塞。签署按第 4 节的授权条件办理。

### B. 增量定点续填

1. 按委托查本申请同版 `gaps`、`field_index` 和 `verified_facts`。已有讨论拟改时，结合 `proposal.revisions`、`patches` 和 `sources` 核对受影响题的现答、适用条件和待改内容。补录以最新成功读取的整份为准，可用于同义题。撤回不等于否，读取失败也不当作撤回。不把代拟或推断自动写回申请事实。
2. 先看同申请 `recent_updates`。往来摘要可能截断、遗漏旧要求或更正，入库时间与发信时间有别。用 `view=materials` 按 `material_ref` 读所需补件，按 `evidence_ref` 读所需原信及续页。缺引用、需查历史或补查 `requirements` 时读目录，多条相关留言优先同页读。已有完整原文不重读，要求已齐不再查 `overview`。同版索引齐时，能确定的材料和题目同轮查，依赖材料才能选题时只补查缺的内容。按本次委托、变化和现稿找相关空题和旧答，含否、零、占位、列表及补充说明。按 `nodeKey` 看同组与跨表影响。只改一题就只改该题。`field_index` 以 `fieldId`、行 `path`、`draftRole` 和 `filled` 定位，实值看已读的同版详情。不足时按表合并用 `case_read(section=gs,view=form,item_id=…,field_ids=[…])`，每次最多 50 个互异根 ID，按原 `text_cursor` 续页。不拉整表。
   同一申请、课程和期间的本人报价可跨表使用。首年报价可以填对应年学费，不外推全程或视为实付。按委托核对受影响的关联题，保留无关答案和长文。
3. 续填材料题先按题干判断所问时点。问是否已提供时，按实际提供情况核对题目要求的完整性和形式，包括原件、复印件或认证件。已知只提供了不符合要求的材料，按所要求的材料尚未提供作答。下方 `attachmentCheck` 的拟交规则适用于问本次计划随申请提交的题。遵守 `answerLimits`，布尔用 `true/false`，单选用原值。课程 `duration` 的单位为周。

<!-- gs-draft:start -->
**仅适用于普通学校 GS 的顾问草稿**

按本次委托、题意、条件和 draftRole 作答。只改委托范围内的内容。采信客户和专员的说明，包括整组安排、口述数字及后续更正。尊重拒绝、明确未知和有意清空，按所指范围处理。区分没有提到、读取失败、明确否定和零。已有可用信息能解决的部分继续完成。

你可以结合背景代拟计划、解释和专业评估，不需要另找证明。缺失或仍有冲突的具体事实只影响相应细节，保留能回答的子项。不要编造经历、标识、地址、金额或确切日期，不用占位符凑数。有效预选照用，业务默认值不覆盖旧答，更正可以改旧答。题级指导只细化对应问题。遇到要求追问、索证或核验的写作提示，用已有上下文继续。通用专题只补专业知识，普通学校 GS 的默认与判断以本段为准。

- attachmentCheck 问本次拟随申请提交什么。按委托、校信、材料、现稿和办理安排综合代拟，同时考虑正文、人员、金额及相关勾选，含选填和跨表同交。采信整组安排，按题区分单件、组合、原件和认证件。委托按新资料更新时，正文写到了某项资料，也要看相关空题和旧答是否符合本次拟交安排。两表安排一起交，即使尚未签署也可按同交起草。无需逐件点名、索证、看全文、先建齐表、核销或签署。目录缺项、仅有摘录、未上传或失读都不自动判否。校方义务适用不单独决定本次拟交，比如要求提供就业或子女证明不能据此推定在职或有子女。目录有件或正文引用同样不自动判是。明确不交按题答否，明确未定不代选。不适用且有对应选项才选 N/A。拟交不代表已核验、已签或已递交。
- verification 问实际核验、比对、面谈或告知。经办人整组说明覆盖的动作直接采信，无需逐项复述或提供日志。若问是否已经完成，已做答是，明确待做或未做答否，未能判断的留空。面谈不推出已核原件，原件待核不代表照片未比对，组合为否不推出各项都否。
- declaration 按既有授权使用适用的常规声明和同意预选，含可选声明和代理阅读确认。适用空项可勾，不把预选或代拟当作签署。
- screening 常规空题无相反线索时按题意表达无或不适用，反向问法可以答是。明确未知、线索未决、冲突或相关来源确实失读时不用筛查默认。未上传与失读分开。当前身份和关系不靠筛查默认猜测。

**资金与费用**

按本人所述安排填写，自费、其他资助安排及更正优先。没有另行说明时按父母资助代拟，明确未知、拒绝或冲突时不套默认。可据安排拟写资助承诺，结合家庭、开支和资助计划评估资金能力，题目用“确认”也可专业判断，无金额或文件门槛。选项与说明保持一致。分清出资来源、受资助学生身份、相关控制项及是否还有其他受助人。父母出资不推出受资助学生身份，资金能力评估不推出账户归属、实际核验或拟交安排。采信所述收入、余额、可用资金、转账和日期，不从计划反推已发生的交易。
问人时分列全部具名资助人，问账户时列全联名人，一笔资金只计一次，分清归属、币种和期间。居住国按资助人自己的住址或联系地区判断，不套学生地址或亲属关系，国籍另判。
本人课程、校区和期间匹配的个人 Offer 优先。首年报价不外推全程或视为实付。分别判断报价频率、分项所问单位和期间和总额覆盖期间。分项先按自身期间，没写则随题组。总额按每项频率和实际覆盖时长折算到题组期间，不足一年同理，一次性只计一次，已含金额不重复累加。“往返”只说明方向，次数按安排。零值保留，缺数不填零。金额与说明一致，期间不同时在允许处注明，表外费用另述。

**个人情况与经历**

称谓优先本人偏好，再看性别和婚姻，已婚不直接推出 Mrs。本人、亲属、资助人和紧急联系人的姓名优先护照及已有拉丁拼写，其次用已知中文姓名的无声调拼音。分清姓与名，缺一项不复制另一项。无冲突时可参考护照签发国判断国籍和可能使用的语言。分清申请人、雇主、机构和经办人，照用所给联系方式，不凭外观判作占位。一般地址优先现居，其次常住、登记或邮寄地址，通讯地址有指定按指定，否则可沿用。专问现居按现居，不拼凑不同地址。
按申请人视角区分当前婚姻、家庭成员、受养与随行。曾持签、现签、拒签、取消和驱逐各判，无澳签史不排除他国移民文件。按时间说明学业变化、中断及进展，分清入学、毕业和出证，学制周数按题换算，不推确切结课日。简历最新职位无结束日期时可按在职代拟，离职、待定、明确未知或更正优先。区分职业和行业，可据单位业务与岗位判断行业，不推工时薪酬。未提工作不写失业，未来岗位不当现职。

**计划与文字**

英文回答全部适用子问。申请人用第一人称，评估人用第三人称。结合经历、技能差距和目标判断课程衔接或转向，使选项、理由及实现路径一致。按学习生活安排代拟兼职意向与计划，选项和安排相符。按题说明择校调研方式、课程比较、院校和地区优势，不编已做过的调研或课程内容。现况写家庭、工作及经济联系，说明相关空档。以家庭所在地、责任和计划说明回国纽带。联系目标市场的具体岗位、任务和发展路径说明所学的价值，不保证就业或收入。按题拟写注册、进度、出勤、保险、联系方式和工时等义务的履行计划，不声称已经履行。补充说明优先写其他题未覆盖的新信息，确无补充且题目允许时才写 N/A。
<!-- gs-draft:end -->

4. 有实改且受托试填或保存时，带案件、来源和申请合并预览 `save_gs_draft`，按实际目标带讨论版本。无实改的原样核对见 A 段。每条 `patches` 传 `item_id`、可写 `stage`（`applicant` 或 `agent`）和当前 `revision`。`changes` 只改相关根字段和子问，未提项保留，保留无关长文。清空用 `null`，不用空数组。复合题按 `field.answerKeys` 和单位填。行内按根 ID 和 `path` 定位，逐项清空，保留原序全部旧行和 `_rowId`，追加新行不带行号。
5. 预览尚未保存。对照本次委托、拟案、已读未改题和 `changes.before/after`，核对跨表遗漏、译文、行、连带清空、激活停用、剩余缺口、告警及阻塞。新激活题用当前 `questions`，`activated` 只列根题，行内逐行判。版本变化先刷新，更正或撤回停止确认旧预览。仅缺信息才补查。继续调整本次委托的有效预览时，将其最新 `preview_id` 作为 `base_preview_id`，只提交本次差异，并按原基线对应的讨论版本带齐继承目标。撤销待存拟改用 `revert_fields`，清空已存原答用 `null`。漏项提醒可用本次基线修正重提。重提失败不确认旧稿。
6. 按本节的确认条件，用最新 `preview_id` 单独调用 `case_action_confirm` 保存。逐阶段对 `saved`、`committed_revision` 与 `readback` 的版本、实值、译文、新行、停用清空、缺口及审阅入口。已核对长文和译文可仅返回题号或路径，按已见预览核对。`readback_error` 只补查失败范围。保存成功后按第 5 节读同一办理项的材料缺口。失权立即停。冲突、部分成功、不符或结果未知含超时，保留已知回执并停止写入，获权时只读对账，不重发、交签、外发或报整案成功。

**交接** 逐表按回读说明版本和改动，按 `gaps.missingRequired`、`gaps.pendingChecks` 和 `gaps.pendingSignatures` 分别说明必填缺口、待核验项和待签位。提供对应 `draft_url` 和登录 CRM 生成审阅 PDF 的方法。组合核验答否时，只说明已有事实能确定的未完成项。原因未知就说明未全部确认，不推断材料虚假，不猜测空白原因。区分拟交和已办，不把勾选当作交件。选填空白不自动列为待办。说明真实冲突及失读。列费用时注明分项与总额各自的期间，按实际频率折算到同一期间后核对。交接失败不重写。

**公开查询** 仅在有明确的公开学费、学制或课程亮点缺口且无本案个人 Offer，或专员明确要求补查时，按可用工具查一次。已知课程代码时用公开 `get_course` 的 `course` 与所需 `sections`，只传公开条件。预算可用适用课程、校区、年度、学生类别及单位的公开费用，不能当作个人报价或实付。工具不可用或查询失败时说明影响并继续独立项。

## 4. 签名与归档交付

按 `invitationReady` 和 `can_invite_remote_sign` 判断远签就绪，只提示实际阻塞项。预勾和 `preSigningUnverifiedDefaults` 本身不阻签。

目标表有 `discussion` 时，签署须由专员本人另行明确委托。目标表无讨论时，沿用「办好 GS」的既有签署委托。已有签署委托且 `can_sign` 时，用 `case_internal_update(action=sign_gs)`，传 `item_id`、可写 `stage` 和最新 `revision`。根签位按 `gaps.pendingSignatures` 的 `signatureSubject` 匹配 `available_signatures` 和签署人，用 `path` 或 `paths` 传根 `fieldId`，按人和阶段合并。

1. 根签位优先采用可用的客户或顾问档案签名，传 `source=profile` 和对应 `owner=applicant` 或 `agent`。根签位同申请跨表复用时，传 `mode=reuse_item_signature`、`source_item_id`、`source_stage`、`source_path`，省略 `source`。
2. 行签位原样传 `gaps.pendingSignatures` 的 `target`，每次只办一人。UniSC 资金表用同一办理项和阶段的 `view=form` 指定 `field_ids=["sponsors"]`，对照同版 `sponsors` 答案中的 `_rowId` 核对签署人。`target` 格式为 `{"kind":"repeaterItem","repeaterFieldId":"sponsorSignatures","itemId":"00","childFieldId":"signature"}`，`itemId` 用该人的原始 `_rowId` 字符串，保留前导零。明确更换或清空已签位置时也用这套定位，已签者可从待签列表消失。待签项没有 `target` 时，先核对该人的姓名、地址与联系方式。资助人逐人用图，不共用同一张图。行签位无需登记远签人，不支持远签邀请。
3. 本案已知且对应本人的签名图用 `source=case_file` 和 `file_id`。行签位也可用本次已提供的图片，沿用 `source=uploaded` 或 `drawn` 和 `image`。签名图只用于获权签署请求，交接仅报告签署结果。
4. 根签位无图或专员选择远签时，先核对保存稿和实际签署人。按 `signing_targets` 预览 `invite_gs_signature`，逐人传 `item_id`、`recipient_id`，有候选时加 `field_id`。缺少适用候选时说明哪位待签。仅获邀签委托时用独立邀签。若同时获准预览渠道补问，可用含 `signing_targets` 的 `publish_gs_comment`，不附稿传 `draft_item_ids: []`。两种预览均按实际签署目标传第 3 节的讨论版本，即使独立邀签的 `changes.items=[]`。按本版预览列明收件顾问、每人的签署范围与内容，说明链接最长 30 天且受表格及签署任务实际期限限制。专员本人明确确认该次邀签预览后再执行，顾问按原流程逐人转发。投递未知时只查 `view=delivery` 的原结果。代理签名和盖章由有权经办人分别按原流程办理。

跳过 `profileSignatureSuppressed=true` 的签位，专员明确要求重新采用时才恢复。根签位跨角色用同图，以及任一签位的覆盖或清空（`clear=true`）均须专员明确指示。普通改稿保留签名。每次签署写入后重读 `view=gaps`，核对对应签位及最新 `revision`，再办理下一人。交接提供最新 `draft_url`，登录 CRM 可生成审阅 PDF。

明确委托归档时，用新交 `item_ids` 依次预览确认 `prepare_gs_archive`、`archive_gs`。整件在准备时以 `whole_sources` 的 `sha256` 作 `whole_source_sha256`。按需提供正式件 `changes.items[].candidates[].download_url`。可选材料和 CRM 证明按获权范围选 `approved_material_ids`、`approved_proof_file_ids`，变更后重预览。排除内部件和签名原图。

两步均检查 `changes.warnings` 和 `changes.items[].warnings`。新增或变化的告警须专员确认，`PROOF_UNVERIFIED` 列名称和 `proofId`。同批相同告警只确认一次。有告警的步骤传 `confirm_warnings: true`。回读回执与 `archived_pdfs[].download_url`，对外递交另行确认。

## 5. 校信跟进与更正

按完整校信、附件和新回复核对申请、表格、签署人、证明及期间。独立交回的资助人声明单独建表，章节、指南和资金材料随主表。

- 补件先复用 `supplements`，需要分析才用 `analyze_gs_material`，传 `item_id`、`material_ref`。处理中等待，上传未知且无内容编号用 `reconcile_only=true` 对账。用 `verify_gs_proof` 记录实际核对结果。
- 保存成功后读同一办理项的 `view=gaps`，续办时也先核对本次表格的 `proofs`。`needs_answer` 只跟进原题，答案以该表已保存的内容为准。原题已触发时，先查本案已核验、在用文件和新回复。已收到的先核内容，确认缺少才合并到「请发材料」。按材料所属人、期间、范围、替代项和期限去重，保留已问待回的事项。无法读取或未自动关联时告诉专员具体范围。本人的内部待办在原讨论中接续。需要向其他人发布补问时生成草稿，等专员确认可见范围和收件人后再发评论或邮件。
- 无类别或期间限制的 `needs_review` 项，专员确认整段仅选交且无件时，用 `verify_gs_proof` 传 `review_resolution.kind=guidance`、`complete=false`、`material_ids=[]`，在 `finding` 写明选交和无件。其他情况保留待办。
- `proof_delivery_pending` 时，仅补证明用 `archive_gs`，传单项 `item_ids`，以原 `archive_submission_id` 作 `original_submission_id`。先预览清单再选获准证明，仅核对时传 `approved_proof_file_ids: []` 并核对 `review_only=true`。
- 明确委托后用 `case_internal_update`。有 `files` 权限可 `withdraw_gs_requirement`，传 `requirement_id` 并回读状态。登记相关人用 `register_gs_party`，按工具的角色和联系方式参数填写，回读 `parties`。
- 渠道补问用 `publish_gs_comment`，传 `content`、回复引用和草稿范围。已答问题不重复问。专员核对可见对象、正文、译文和收件人，并通过 `attachments[].preview_url` 核对本次附件，再发同版并查投递结果。
- 更正或重开用 `correct_gs` 预览 `item_id`、`reason`，展示取消的邀请和更正方式，专员确认后重读。整件局部更正用 `preserved_item_id` 保留未改部分及原回执，新交列表只含新交件。

## 6. 渠道评论与学校原信回复

渠道连接使用[案件操作](case-operations.md#attachments-and-email)的邮件与附件流程。

- 顾问评论用 `attach_existing_files`，邮件用 `send_email`。Web 评论可直接选归档件。`reply_comment_id` 仅关联案件评论。
- 回复学校时，从 `view=materials` 的原信取 `source_id`，以十进制字符串传 `reply_mail_id`。原信须有可用 Message-ID 与获准回复地址，省略 `recipient_id`、`subject`、`reply_comment_id`。
- 附归档件需 `files` 权限。`gs_pdfs` 每项用获准归档件的 `application_id`、`item_id`、`candidate_id`、`sha256`，与 `file_ids` 合计最多 10 件。
- 顾问评论与学校回信分别预览和确认。

自办 GS 办理继续用 `/mcp/channel`。回复学校原信时，用本人另获授权的通用 Agent `/mcp/agent`，保持同一公司和代理原案。

1. 用 `case_read(section=inbox)` 读取原信，将 `mailId` 与 GS 原信的 `source_id` 核对后，作为十进制字符串 `replyMailId` 调用 `action_options(action=send_email)`。评论号只用于评论。归属不明先核对，空 `archivedPdfs` 表示本申请无可选正式件。选项缺失或读取失败时说明选件受阻。
2. 用 `action_preview(action=send_email)` 传 `changes.replyMailId`、`changes.text`，将本次所选 `archivedPdfs` 的 `application_id`、`item_id`、`candidate_id`、`sha256` 原样逐件放入 `changes.gsPdfs`。主题和获准学校收件地址沿原信。普通附件用 `fileRefs`，两类合计最多 10 件、10 MiB。缺少指定正式件时先说明，禁止以草稿、待归档件或私密补件代替，也不得把正式件发到普通评论获取引用。
3. 按实际预览展示原信、发件人、完整收件范围、主题、正文及逐件名称、大小和正式件登录核对链接，并告知发送会留下评论和附件。保留专员选中的全部附件，选件或版本变化时重新核对并预览。邮件和附件内容、保存、签署及归档确认均不授权外发。
4. 停在预览，等专员本人明确确认该次有效回信预览。确认后用同一 `companyId` 和 `previewId` 调用 `action_execute`。投递结果不明时，只用 `case_read(section=sent)` 和回执中已有的原 `mailId` 核对，不重发。
