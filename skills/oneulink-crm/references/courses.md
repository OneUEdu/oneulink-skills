# Courses and start dates

## Names and annual records

Use courses_list to locate a school's courses. Its year parameter validates the operating year; it does not filter the list by that year's fees or enrollment closure. course_get supplies the selected year's current values. The year must match both the user's evidence and crm_context.years; do not default to the current year. The year is the commencement year the annual record applies to: when a price list is split by start date, each start date's fees belong to that date's year. When a legacy price list covers only part of a year, the annual scalar has no cutoff field. Record the limitation in the edit reason and report what remains unrepresented. For a structured fee use the applicable date fields on the fee record.

| shared field | Meaning |
| --- | --- |
| courseEnName / courseCnName | English/Chinese course name（英文/中文名称）, shared across years. The English name cannot be cleared; null clears the Chinese name. |
| newVersion | Replacement course CRICOS code（替代课程）. Must identify another existing course at the same school, not itself. null removes the manual association; it does not close enrollment, delete the original course, or migrate data. The website prefers an existing manual target open for enrollment, otherwise it may fall back to automatic matching. Clearing this field does not guarantee the website stops recommending a replacement. Set it on the old course, pointing to the replacement. Until the old course is closed for the relevant years (annual.isClose=true), the website and public MCP only show that a new code is registered; after closure they show the old course as replaced. Keep fees and start dates on the new course, and update packages that still list the old code. |
| tuitionFeeViewMode | normal=default display（按默认显示）, week=weekly display（每周）. This changes presentation; stored tuition remains a total amount. |

shared and annual have independent revisions. Send only the revisions for modified groups. A shared-name change still requires an allowed year, but does not change that year's fees.

## Annual fees and student categories

For both `offeringMode=legacy` and `offeringMode=structured`, use `course_update` to maintain the course year's baseline tuition and duration. Use the baseline tuition or duration when the applicable scoped records do not supply it for the requested audience, campus, year level or other dimension. 分档收费和方案年度规格按[正交收费录入流程](#structured-pricing-workflow)维护。人工付款使用正交付款清单，旧年度 `*PaymentPlan` 字段仅用于 `legacy` 课年。

All amounts below are non-negative integers in AUD; durations are non-negative whole weeks. null clears a recorded value; 0 is valid. The website may fall back to another fee category. An empty value or 0 does not guarantee an empty or free public quote; do not treat a fallback display as the selected year's recorded data.

| Webpage group | Total tuition / duration | Other fees |
| --- | --- | --- |
| Offshore international students（国际学生·境外） | totalTuitionFee / length | registrationFee registration（注册费）; materialFee materials（材料费）; internshipFee internship（实习费） |
| Onshore international students（国际学生·境内） | onshoreTuitionFee / onshoreLength | onshoreRegistrationFee, onshoreMaterialFee, onshoreInternshipFee |
| Domestic students（本地学生） | domesticTuitionFee / domesticLength | domesticRegistrationFee, domesticMaterialFee, domesticInternshipFee |
| Online study（线上授课） | onlineTuitionFee / onlineLength | onlineMaterialFee |
| VOE international students（国际学生·VOE） | voeTuitionFee / voeLength | voeMaterialFee |

### Domestic tuition by study mode

Record domestic online total tuition in `annual.domesticTuitionDetails.online.totalTuitionFee` as whole-course AUD, even when no duration is known. The legacy `annual.onlineTuitionFee` is a separate category. Keep the existing domestic amount in `annual.domesticTuitionFee`. Set `annual.domesticTuitionDetails.onCampus: true` only if the school confirms this amount applies to on-campus study.

Record English conditions in `onCampusCondition` and/or `online.condition` for the applicable mode. For early-cohort or limited-intake rates, retain the eligibility and intake window together with the amount. The website and public fee tool display the applicable condition with the rate. Do not infer exact intake dates, treat a conditional rate as a standard quote, or apply it across years without evidence.

Read the requested year first. Updating `domesticTuitionDetails` replaces the object, so preserve unaffected study modes and conditions. Omit the object for ordinary edits, or pass `null` to clear it. When recording a domestic study-mode amount or condition, leave the shared `isAccurateFee` unchanged unless the entire annual fee record is being verified.

The website displays VOE as a separate fee category labeled “VOE 课程”. Course-list fee options require positive tuition and duration. Course details can also show a category with only a payment plan. Record tuition and duration only when the source confirms them. Online study and VOE use separate fields.

Each group is stored independently, without automatic propagation or conversion. An onshore international student is not a domestic student; “onshore” alone does not justify writing domestic fields. Changing tuition does not automatically adjust duration or registration/material/internship fees. The Agent must explicitly save fee verification as described below; the backend does not infer it from an amount change.

Save the school's whole-course baseline tuition in the annual total fields. Record an annual charge only when the evidence gives one, using the structured fee billing unit that matches its coverage. For school courses (K–12), `cricos_registered_average` is a reference for the applicable registered tuition and duration when no applicable school quote takes precedence. Use the value and basis returned by the API. A search value marked `annualized_from_total` is a calculated budget figure. Keep both figures separate from confirmed school charges, and never calculate or save an annual charge from a course total and duration. The primary display prefers the visitor's onshore or offshore category before falling back to other groups with data.

For a supplied weekly rate, establish the category, billable weeks, and whether multiplying a constant weekly rate is appropriate. Do not enter a weekly rate as total tuition or infer duration from the course name. Fractional durations are unsupported; do not round them yourself.

Material fees in every group are the whole-course total, not a yearly amount. When the institution charges materials per period (for example A$350 every six months), save the total the course incurs at its quoted duration and state the basis in the edit reason; do not save only the first instalment. A course-level enrolment fee belongs in the group's registration fee; a school-wide application fee belongs in `school_update.applicationFee`. When one price applies to onshore and offshore students, fill both groups explicitly. Duration is the number of weeks the institution quotes for this way of studying. If the institution only admits students with credit transfer and quotes the reduced weeks (for example 31 weeks while CRICOS registers 72), enter the quoted weeks and record the prerequisite in academicEntryRequirements. Weeks inside a package belong to the [package tools](#packaged-course-feedback), not to the single course.

## Fee verification when updating amounts

For ordinary `legacy` annual fee amount updates, include `annual.isAccurateFee: true` in the same `course_update` patch as the changed amounts for that course and year. This covers tuition, registration, materials and internship fees, including zero. If the user requests an estimated or unset status, use false or null as requested. When recording domestic tuition by study mode, including a corresponding correction to the campus amount, preserve the existing course-year flag unless the full annual record is being verified.

Read back the saved amounts and `annual.isAccurateFee` with `course_get`. The completion summary must state the course, year, changed amounts and persisted precise/verified status, including any explicitly requested exception or failed verification-flag save. Do not report “verified” from the submitted patch alone. Apply the same rule to each fee-changing batch row and its result summary.

`isAccurateFee` is one course-year flag, not a separate flag for each fee category. A change only to duration, display mode or descriptive text does not invoke this default. Standalone discounts and packaged-course tools have their own contracts and do not expose this flag; do not invent a patch field or change an unrelated annual course record. Explain any verification status that the available tool cannot persist. The default does not permit guessing missing amounts, categories or years, or claiming that an official source was checked when it was not.

## Structured pricing workflow

1. **读来源。** 从学校官网或价目表核对费用项目、金额、计费单位、封顶、适用学生、生效期和币种。只把确定可公开的证据设为 `public`，其他来源用 `internal_only`。B2B 代理返佣不进入收费、优惠、备注或译文。
2. **定位学校、课程及年度。** 用查询结果确认学校、课程代码和实际适用的开课年度。通过 `course_get` 读取课年 `offeringMode` 与基本学费，按实际需要读取方案、收费、优惠或人工付款集合。核对受众、校区、年级、入学季和项目。Reception 传年级 `0`。学校级优惠按来源限定对象，课程未限定时不填课程代码。
3. **拆分资料。**

   | 资料 | 写入位置 |
   | --- | --- |
   | 一张价表含基本学费、材料费和兄弟姐妹优惠 | 以 `course_update` 保持确认的课年基本学费。分档或有独立计费规则的学费、材料费写收费行，兄弟姐妹优惠写优惠记录。金额、单位、封顶和适用范围分别保留。尚不能自动判定的条件如 `sibling_rank` 放在 `scopeAttrs`，标明需向学校核对。 |
   | 新校首次只录一项奖学金 | 读取 `scholarship_benefits_list` 后直接以 `scholarship_benefit_save` 录入。需要建方案或收费时另有明确的业务事实和授权。 |
   | 同一来源发布修订价表 | 核对原记录并沿用同一 `sourceKey`、`lineKey`，列出新增、覆盖和待核差异。重复提交修订更新同一条记录。 |
   | 只改中小学实际开放的入学年级 | 先用 `study_options_get` 读取指定年度的现值与 `revision`，再通过 `study_option_year_upsert` 更新 `patch.extraAttrs.open_entry_years`。按[开放年级录入约定](orthogonal-pricing.md#中小学开放入学年级)保留该年度的其他扩展属性。 |
   | 一次录入三条或更多收费 | 使用 `fee_records_bulk_import`。先预览，将校验结果和实际待写对象交给顾问，再按第 5 步完成。 |
   | 纯学校或课程说明，例如校服由学生自行购买 | 根据适用范围更新已有学校档案或课程说明，保留其他有效内容。当前入口缺匹配字段或权限时说明未完成项。 |

4. **匹配已有记录。** 方案按 `optionCode`，共享信息用 `study_option_save`，年度规格用 `study_option_year_upsert`。收费、优惠、人工付款按 `sourceKey + lineKey` 匹配，并使用各集合最新 `revision`。付款清单经 `manual_payment_plans_list` 读取、`manual_payment_plan_save` 保存。跟随[字段和金额约定](orthogonal-pricing.md)，只提交有依据的变更。
5. **预览并写入。** 三条或更多收费，或收费与年度规格联动时，调用 `fee_records_bulk_import(dryRun: true)`，按预览返回的 `resource.summary.downgradeReasons` 告知顾问哪些是仅展示、原因是什么，并列出本次真正待写的对象。顾问确认前不正式写入。确认后使用 `dryRun: false`，原样传回 `previewDigest`、同一批 `patch.records` 和如有的完整 `patch.studyOptionYear`。任何待写字段或相关版本变化时重新预览并确认，包括只修改年度的 `patch`。正式批导必须传 `idempotencyKey`。重试同一次提交时复用该操作键与原请求。少量独立收费可在已有授权下用 `fee_record_save`。正交记录删除由顾问在 Web CRM 操作。
6. **回读核对。** 使用对应列表回读变更记录。课程相关变更用 `course_pricing_preview` 查询同课年、同受众和适用范围，核对实际报价、基线回退和付款条件。可读取官网时核对三语与 `publicItems` 展示，依据回读结果报告已保存项和待核项。

## Payment plans and upfront payments

Check [first payment and instalment evidence](course-arrangements.md#verify-a-first-payment) independently. For a structured course year, follow the [structured pricing workflow](#structured-pricing-workflow). For a legacy course year, use the [payment plan guidance](course-arrangements.md#optional-payment-plans) when the current tool exposes annual payment plans. It covers amount units, whole-plan replacement, public wording, course-year grouping and upfront payments. Total tuition remains independent of the payment plan. For placement flags and hours, see [shared placement fields](course-arrangements.md#existing-shared-placement-fields).

## Annual flags and supporting information

| annual field | Meaning and related behavior |
| --- | --- |
| isClose | Enrollment closed（停止招生）: true=closed for that year, false=open, null=unset. Does not delete the course or change dates. |
| isAccurateFee | Precise/verified fees（精准学费／费用已核验）: true=verified, false=unverified, null=unset. For ordinary fees and the domestic study-mode exception, follow the rule above. The public international-student fee display shows a verification notice. Retain the actual source and user instruction in the edit reason. |
| tuitionByScholarship | CRM label: 学费按奖学金显示. The public website displays “奖学金项目” (scholarship program) and a note that the corresponding tuition concession is fully provided by the school as a scholarship. This does not mean all tuition is waived. It neither associates a scholarship record nor calculates an amount. |
| domesticHasGovernmentSubsidy | CRM label: 本地学生政府补贴. The public website displays “政府补贴” (government subsidy) for domestic fees. The price still comes directly from domesticTuitionFee; the flag does not subtract a subsidy or establish individual eligibility. |
| courseInformation | Annual public course description（课程简介）, **English source text; write in English**: course overview, teaching content or learning outcomes, supporting existing rich-text HTML. Not fallback storage for unmapped locations, fees or feedback. Preserve unrelated existing content and images; see [destination selection](editing.md#choose-a-destination-before-writing). |
| courseUrl | Annual course source URL（课程来源网址）. The backend requires a valid http/https URL. |
| academicEntryRequirements | Annual academic entry requirements（学术入学要求）, **English source text; write in English**, plain text with line breaks, maximum 100,000 characters. Course-specific academic eligibility and selection conditions; follow the classification below. Omission preserves; null or whitespace clears. Does not change English requirements, fees or other years. |
| english | Annual English requirements note（英语要求说明）, **English source text; write in English**, plain text. Preserve applicability, exemptions and alternatives here. Verified thresholds for IELTS, PTE and the tests under `englishTests` also require the corresponding structured scores; this note does not populate them. Tests without a structured field stay here. |
| researchDegree | Annual structured research-degree details（研究学位资料）for doctoral and research master's courses, **English source text; write in English**. Whole-field replacement; see [research degree details](#research-degree-details). |
| intakes | Deprecated intake note（旧入学说明）retained for historical readback only. No daily web editor or MCP write field; never reuse it for academic conditions. Actual dates use the existing structured date tools. Do not rewrite or migrate old content automatically. |
| ielts / pte | Annual entry-score requirements; see below. |
| englishTests | Annual scores for other supported tests and test-result validity; see [other tests](#other-tests-englishtests). |

All four boolean flags accept null to unset them; null is distinct from false. Text and URL fields can be cleared with null. The API saves submitted fields. When a year has no recorded row, GET returns null; an edit may populate that annual record, but must not automatically copy the previous year.

## Teaching arrangements and practical sites

`annual.teachingArrangements` stores the selected year's class schedule and practical (workshop) locations, for the course in general and optionally per course campus. A practical site that is not a campus record, such as a commercial kitchen or automotive workshop, is a `workshopLocations` entry `{name, address}`: an optional site name and the full street address with suburb, state and postcode. It is shown as course information; it does not create a campus or change enrolment-campus relationships. Use `{campusId}` only to reference an existing campus of the school.

A campus entry that omits workshopLocations inherits the general entry; `[]` explicitly lists none for that campus. The field is replaced as a whole, so read the current value and resubmit the entries to keep. It is stored per year and not inherited: when the same sites apply to several years, write each year.

See [course arrangement fields](course-arrangements.md#optional-annual-teaching-arrangements) for campus IDs, custom addresses and timetable inheritance.

## Academic entry requirements

Edit `annual.academicEntryRequirements` through `course_update` with the selected year's annual revision. Read the complete current text before replacing it and retain still-valid conditions. The source is English; faithfully translate supplied Chinese prose without inventing a qualification, score, assessment date or certainty. The API stores text; it does not calculate eligibility or guarantee admission. Do not copy a previous year automatically. `china_requirement` is a deprecated, read-only legacy field, not this field's source or fallback; never migrate its old values by inference.

Use this field for an institution's established course-specific academic entry and selection conditions:

- Required school completion, qualifications, degrees, relevant disciplines and prerequisite subjects.
- Prerequisite courses the institution imposes, including ones completed at another provider (for example “students must complete SIT30821 Certificate III before this Certificate IV”). A training.gov.au statement that a qualification has no entry requirements describes only the national qualification; it does not override the institution's own rule.
- Grade thresholds such as GPA, WAM, average marks or ATAR, retaining the original scale, calculation basis, applicant group and applicable qualification.
- Portfolios, research proposals, auditions or academic interviews explicitly required for academic selection. For doctoral and research master's courses, also structure these in `researchDegree` (see [research degree details](#research-degree-details)).
- Relevant professional experience only when the institution explicitly accepts/requires it as an entry qualification or alternative academic pathway.

Preserve separate admission pathways, AND/OR relationships, conditions, exceptions and applicable groups/intakes. A bare “65” does not establish 65%, a GPA conversion, a country-wide equivalence or a guaranteed offer. Clarify missing information only when it materially changes the authorized edit. Keep source links, known source dates and the basis for verification in the edit reason or linked feedback; the save timestamp is not a verification date.

### Entry scores by country

When the institution publishes entry scores by country or qualification, write them as one score table inside `academicEntryRequirements`:

```
Published entry scores by qualification
China — Gaokao — 60%
India — CBSE and CISCE — 65
India — State Board Examinations — 75
Global — International Baccalaureate — 25
UK / Global — GCE Advanced Levels — 7
```

- Leave a blank line before the table and put a heading on its own line directly above it.
- One line per score: `Country — Qualification — Score`, separated by em dashes (—). A country with several accepted qualifications gets one line each.
- Use common English country names (China, Hong Kong, Taiwan, UK, USA, South Korea). Write `Global` for a qualification accepted regardless of country, and `UK / Global` when a row is both that country's qualification and accepted from anywhere. Australian Year 12 results go under `Australia`.
- Copy the score and its scale exactly as published. Do not convert scales, add a percent sign the institution did not write, or fill in a country it does not list.
- Keep the admission pathways and other conditions as prose outside the table.

The public course page reads this layout. It shows the visitor only the rows for their selected passport country, lists the `Global` and `Australia` rows for everyone, and keeps the remaining rows behind an expander. A country without a row is shown as not published. Scores written as a paragraph, a Markdown table or with another separator are displayed as plain text and are not split by country, so reformat such text into this layout when editing a course whose institution publishes scores by country. After saving, read the course back and open the public page to confirm the selected country shows the expected rows.

IELTS/PTE, language exemptions and language-course pathways belong in the existing English fields. Dates, fees, discounts and course overviews use their own fields. Visa eligibility, health checks and placement compliance are not academic criteria; report a missing destination in OneULink CRM handling when no accurate field/tool exists. Internal advice belongs in consultationNote only when it independently fits that purpose. Unverified reports remain feedback/handling records rather than becoming established requirements.

This classification governs CRM resource editing, not feedback submission. Users may report any subject; lack of a writable destination never invalidates their feedback. OneUEdu feedback guidance only helps the Agent write a stand-alone report a consultant can understand without the chat. See [CRM feedback handling](feedback.md#choose-the-destination-after-verification).

Illustration only: if the institution explicitly establishes “a relevant bachelor degree with at least 65% average OR another bachelor degree plus two years of relevant experience”, retain both complete paths and the meaning of OR. Put an accompanying IELTS 6.5 requirement in English fields. A statement about a placement health check remains valid feedback even when no corresponding CRM editor exists. Do not save these hypothetical conditions into a real course.

## Research degree details

`annual.researchDegree` holds structured details for doctoral and research master's courses（博士 / 研究型硕士）: degree type, supervisor policy, entry routes, research application documents, interview, steps, a notice and course structure. Edit it through `course_update` with the selected year's annual revision. Omission preserves the field, null clears it, and an object replaces the whole field: read the current value with `course_get` first and keep every still-valid part. Every key is optional; record only what the institution states. Text is English source; faithfully translate supplied Chinese. Empty text, empty lists and an empty object are removed by the backend. The tool schema states the limits and rejects unknown keys.

Classify each fact before writing:

- **Academic, grade and experience conditions → `entryRoutes`.** One route per alternative way in; routes are OR, conditions inside a route are AND. Write each condition as a complete sentence and keep the institution's scale (“Average of at least 65%”, “WAM 70”). Also keep the full prose in `academicEntryRequirements`; the routes do not replace it. Do not split one pathway into several routes unless the source states the alternatives. Put conditions shared by every route (research documents, interview, no guaranteed admission) in `entryRoutesNote`.
- **English, fees and start dates stay in their existing fields** (`english`/`ielts`/`pte`, fee fields, `course_dates_update`).
- **Never infer a supervisor policy.** Choose `required_before_application`（申请前必须取得导师同意）, `contact_recommended`（建议先联系导师）or `assigned_by_provider`（学校按研究计划分配）only when the institution says so; when it is silent use `not_stated`（学校没写明）. A supervisor `note` without a `policy` is rejected.
- **Never infer numbers.** A bare “65” is not 65%, a GPA or a WAM. Record `maxWords` only for a stated word limit, credits only as published (up to two decimals; when total, coursework and research are all given, coursework + research must equal the total). Do not derive credits from unit counts or percentages.
- **`structure.progressionRule` is a post-enrolment progression condition**（升读条件）, for example a first-year average of 70% to continue into the doctoral stage. It is not an entry requirement; entry conditions go in `entryRoutes`.
- For deadlines follow [course intake and window maintenance](#cross-year-start-dates).
- **Documents** list research-specific materials (research proposal, motivation statement, writing sample, referees). `requirement` is `required`（必交）or `conditional`（视情况）only as stated; links must be https official templates or guidelines. General admission documents and English test results are not research documents.
- `interview` is `required`, `possible` or `not_stated`; `steps` lists up to eight stated application steps in order; `notice` is one caution the website shows in a highlighted box.

Read back with `course_get` and report the course, year and saved research-degree parts. Leave unstated parts empty and report them as not provided by the institution rather than filling them in.

## IELTS / PTE

When authorized to update a course's English requirements, read `annual.english`, `annual.ielts`, `annual.pte` and `annual.englishTests` together for the exact course and year. Map every verified numeric threshold to its structured field, and preserve its applicant scope, conditions, exemptions and alternatives in the English note. Submit the necessary note and score changes in the same `course_update.patch.annual`; prose is not a substitute for supported structured values. Already-correct scores need no redundant write, but still require readback verification.

listen=listening（听力）, speak=speaking（口语）, read=reading（阅读）, write=writing（写作）, overall=overall score（总分）. IELTS accepts 0–9 in 0.5 increments; PTE accepts integers from 0–90. The overall score is independent, not a sum or average of components. Do not convert between exams.

### IELTS by destination program

Check whether the year has one IELTS requirement or different requirements by destination. When the connected schema supports it, use `annual.englishTests.ieltsByTarget` for the latter. Do not flatten the rows into the lowest, highest or most recent score. If unsupported, report the gap.

- Each row needs the institution's `targetProgramCode` (explicit `null` for ordinary admission), `targetProgramName` even for ordinary admission, `ielts.overall` and any published `listen`, `read`, `write`, `speak` minima. Keep zero distinct from omission. Include a public HTTP(S) `sourceUrl` and the actual `verifiedAt` date (YYYY-MM-DD). Never store the planning tool's `__standard__` sentinel as a school code.
- An update replaces the whole nonempty array. Retain unaffected destinations and distinct sources for the same destination. Omission preserves the array. When authorised to switch from a single IELTS requirement, clear `annual.ielts` with `null` in the same patch. To switch back, set `annual.englishTests.ieltsByTarget` to `null` alongside the verified uniform requirement. Read back the exact year and compare every destination, threshold and source.
- For example, if only the MBA route changes, keep ordinary admission and all other program rows intact. Verify the affected route on the public result when available. Standalone tuition remains common to the same course selection.

### Uniform IELTS and PTE

For example, verified course evidence stating “IELTS 7.0 overall, no component below 6.5” requires all five IELTS fields:

```json
{
  "annual": {
    "english": "IELTS 7.0 overall, with no component below 6.5.",
    "ielts": {"overall": 7, "listen": 6.5, "speak": 6.5, "read": 6.5, "write": 6.5}
  }
}
```

This is a patch illustration, not evidence about any real course. Retain the actual source's conditions in `english`. “Each component” establishes all four minima; a stated overall alone establishes no component score. Apply the same mapping to explicitly supplied PTE thresholds, never by converting IELTS. An English-medium qualification exemption or a warning that other awards have different requirements does not by itself invalidate the verified thresholds for this course's test-score pathway. Conversely, unresolved course/year applicability or conflicting thresholds for different applicant groups/intakes cannot be reduced to one guessed score set: retain the qualified explanation and record any required structured update as unfinished. A note-only change about exemptions or alternatives with no established numeric change may leave scores untouched; absence of an exam in the source does not establish that its recorded scores should be cleared.

Objects merge individual components. To change only the overall requirement, send `ielts: {overall: 6.5}` and retain omitted components. A component set to null clears that component; ielts/pte set to null clears the whole group. An empty object does not clear a group. The API normalizes an all-empty PTE group to null.

After saving, call `course_get` for the same school, course and year and compare the note and every supported score with the verified source, including already-correct values. If a required value is missing, stale or unsaved, the score update remains unfinished. When handling feedback, do not resolve/close it merely because the note saved; record the gap and retain pending/in_progress until the necessary correction is verified.

### Other tests (englishTests)

`annual.englishTests` holds the other structured tests for the same year. The workflow above applies unchanged: map each verified threshold to its key, keep scope, conditions, exemptions and alternatives in `english`, submit both in the same patch, and read back.

| Key | Test | Scores |
| --- | --- | --- |
| toeflIbt | TOEFL iBT, 0–120 scale | Overall 0–120, components 0–30, integers |
| toeflIbtBand | TOEFL iBT, 1–6 scale | 1–6 in 0.5 increments |
| cambridge | Cambridge English Scale (C1 Advanced / C2 Proficiency) | 142–210 integers; optional `useOfEnglish` |
| duolingo | Duolingo English Test | 10–160 in increments of 5 |
| languagecertAcademic | LanguageCert Academic | 0–100 integers |
| met | Michigan English Test (MET) | 0–80 integers |

Components use listen/speak/read/write/overall as above. For Duolingo, keep integrated `literacy`, `comprehension`, `conversation` and `production` separate from the four individual skills. Record only published fields. Record the overall the institution states; do not calculate it from components, even for MET, whose official overall is the section average. Keep the two TOEFL scales apart and never convert between tests.

Only LanguageCert Academic belongs in `languagecertAcademic`. Other LanguageCert products (for example International ESOL) and other Michigan tests (MET Go!, ECCE, ECPE) stay in `english`, as do tests with no field such as OET or CELPIP. When the source says only “LanguageCert” and the course/page does not establish the Academic test, keep it in `english`.

`validity` records how recent results must be: `{"months": 1–60, "before": "commencement" | "application" | "admission"}`. Both values are required, and the object is replaced whole; null clears it. Choose `admission` for “before admission” or “prior to admission”. Do not leave a stated validity period only in `english`.

Tests merge per component like IELTS/PTE; a test set to null clears that test. Patch illustration, not evidence about any real course:

```json
{
  "annual": {
    "english": "Applicants who completed two years of study in English may be exempt.",
    "englishTests": {
      "toeflIbt": {"overall": 79},
      "languagecertAcademic": {"overall": 61},
      "met": {"overall": 53},
      "validity": {"months": 24, "before": "commencement"}
    }
  }
}
```

## Cross-year start dates

Use `course_dates_get` with the exact school and course. The date revision is separate from annual data. Check the source, year, campus, audience and study option. Preserve all original IDs as strings, including leading zeros. Never use a date or the pricing `intakeKey` as an identifier.

1. Match the formal `intakes` record and its `scopes` entry by their own IDs. Two intakes may start together. For a rolling `intakeRule`, check the actual occurrence and exceptions. Keep orientation, teaching start, teaching end and course end separate. Never derive an end date from the nominal duration.
2. Match each `applicationWindows` record and its `targets` by ID. Verify `targetType` (scope, intake or course), `targetKey`, applicant group, channel, channel course code, round and action. Retain local timezone, time, inclusivity and the full pause interval. A school calendar, display-only entry, unmapped campus or late registration date cannot establish when a course accepts applications.
3. For proof dates use `kind=deadline` and `closesOn` on the documented intake or scope. Use `actionKey=english_result_available` on the language course and `english_document_deadline` on the main course. Do not use either as the application deadline. Missing proof dates leave timing open even when joint application is confirmed.
4. When authorised, use `course_dates_update` with the returned revision as `expectedRevision`, a stable idempotency key and only verified changes. Keep existing IDs at each level, omit IDs for new records and include the required scopes or targets. Mark only confirmed, computable rules `standard`. If a shared window would change another target, resolve its scope before saving. Read back the changed entry, other same-day intake and unaffected campuses. A single pause never justifies closing the whole course year.

## VOE and price entry

VOE commonly means Verification of Enrolment（在读/注册证明）. The [PIA glossary](https://pia.edu.au/about-us/resources-support/glossary/) gives this expansion; [PAX admission information](https://www.pax.edu.au/future-students/) describes a process issuing VOE after acceptance for international students on non-student visas. These are institutional examples, not universal visa-eligibility rules.

In legacy records, VOE is a separate international-student fee group: voeTuitionFee is that category's total course tuition, voeLength is duration in weeks, and voeMaterialFee is the materials fee. It is neither online study nor an administrative fee for issuing a VOE document. Do not enter a separately quoted document-issuance fee as voeTuitionFee. Use an institution's explicit VOE-category quote; do not classify automatically from a visa name or the word “online”.

The following price behavior is established by source code; do not ask the user whether the system deducts these amounts automatically:

- Domestic pricing takes domesticTuitionFee directly. domesticHasGovernmentSubsidy adds a label without subtracting another subsidy. To display a particular subsidized quote, that amount must itself be entered in this field; entering the original price and toggling the flag will not calculate it.
- tuitionByScholarship adds only the scholarship-program label and explanation. Without a separate discount record, the website uses the corresponding tuition field; the flag does not discount or waive it. If only the flag change is requested, leave amounts unchanged.
- With a separate course discount, the course card uses totalTuitionFee as the original price and discountedFee directly as the discounted price. Their difference/ratio drives the savings display. Do not enter a deduction amount as discountedFee, overwrite the original tuition again, or deduct twice. See [discounts](discounts.md).

Ask for missing details only when the institution's specific evidence does not establish the target category, total price, or necessary billing basis. Do not turn the known display mechanics into unresolved business questions.

See [saving and conflicts](editing.md).

## Consultation notes（课程咨询提示）

Edit `shared.consultationNote` with `course_update` and the shared revision. This optional plain-text field (maximum 5,000 characters) applies across years; the tool still requires an allowed year, but note edits do not alter annual fees, intakes or `isClose`. `shared.consultationNoteUpdatedAt` is read-only UTC metadata. Omission preserves the note; null or whitespace clears it. Replacement is complete, so retain other still-valid advice.

Use it for verified course-specific context affecting internal advice or applications, such as a registered course currently lacking enough enrollment to run. A missing public field/tool alone does not justify a note, and a note does not complete the missing public update. Follow [self-contained note writing](editing.md#write-self-contained-consultation-notes) when adding or supplementing it. State the applicable dates or conditions; do not infer cancellation, closed registration, or school-wide unsuitability. Put school-wide facts in the school's consultationNote.

These notes stay inside OneULink under existing course read/edit permissions. Read the exact CRM course detail and, when relevant, the school's note. Neither OneUEdu MCP nor public website pages return them, even for connected OneUEdu accounts. Do not copy internal advice into public fields or external replies without authorization. Avoid credentials or unrelated personal information. Follow [feedback classification](feedback.md) before turning a report into internal advice. A submitted report alone is not verification, and a recorded update time is not evidence that a statement remains current.

## Packaged course feedback

`course_package` is text-only feedback; it need not originate from a file. Read the original and customer follow-ups, then verify school/course codes and use `course_packages_list` to find the existing combination. Use `course_package_get` before `course_package_update`, or `course_package_create` for a new combination. These tools require resource read plus the corresponding existing package create/update permission; missing tools do not authorise writing package prices into a single course or consultation note.

One combination stays one package. `totalTuitionFee` is the offshore package total, including all historic values; `onshoreTotalTuitionFee` is separate. Missing onshore means no quote, never offshore fallback. Update only the stated side; omit the other side to preserve it. If a quote explicitly applies to both, set both prices to the same amount. Duration and material fees are shared, and course order is preserved. Do not divide a package price between course records or overwrite single-course fees. Pass feedbackIds to associate the edit; use the resource revision and a stable idempotencyKey. Read back prices and the website/sync outcome, then update the feedback with actual work and remaining gaps. Saving a package does not resolve feedback.

Each course in a package may carry its own `length` and `tuitionFee` as the institution quotes them for that package, often after credit transfer (for example 31 weeks in the package while CRICOS registers 72). Enter the quoted values; do not replace them with CRICOS or standalone durations. A course's `tuitionFee` is the offshore amount; there is no onshore per-course field. These values do not change the course's own annual fees. Package totals (`totalLength`, `totalTuitionFee`, `onshoreTotalTuitionFee`) are the institution's quoted figures; do not compute them by summing courses.

When an update includes `courses`, send the complete ordered list and repeat every course's `length` and `tuitionFee`; values left out are cleared. Packages have no year, so a saved price applies to all intakes. If a quote covers only some intakes, state that in the reason and report it.

## Major directions（专业方向）

Use `course_majors_get` and `course_majors_update` for directions within an existing CRICOS course, such as Accounting or Finance. They are shared across years and have their own revision; do not use annual `course_update`, descriptions, or consultation notes. Resolve schoolCode/courseCode from query results, then read the direction list. The tools are available only when exposed by the connected server and current permissions.

The internal list includes `auto` (existing usable imported facts), `approved` (manually verified usable facts), `review` (needs checking), and `archived` (inactive). Public consumers see usable options only. An empty public result means no published information, not proof that the course has no majors. The published/recorded list does not establish that the provider's complete catalogue has been verified. A direction list does not establish availability at a particular campus or intake.

Submit incremental `changes`: omit id to add a direction (name required, default status approved); use the existing id to change name, sourceUrl, or status. Retain IDs on rename. Use archived to stop offering a direction and approved to reactivate a verified one. Omitted rows/fields remain unchanged; never archive directions merely absent from an incremental file. Major creation is the limited exception to the general existing-record-only capability. The course itself must already exist and belong to the specified school.

Write official direction names in English; faithfully translate only when the authorized source establishes the intended direction. `sourceUrl` is a public http/https evidence URL (null clears it), not a credentialed or private link. Provide a factual `reason` (required, maximum 1000 characters). Updates use `expectedRevision` from the same course_majors_get result plus the normal stable idempotencyKey and optional feedbackIds. All changes are one transaction; conflicts require rereading and reviewing rather than overwriting.

`selectionRequired` is a separate course-wide fact: true=compulsory, false=optional, null=unknown, omission=unchanged. Record it only when the provider's evidence establishes the rule; having any named directions or hasMajorOptions=true does not establish compulsory selection. `selectionSourceUrl` records the source for that rule. Sources can establish optional selection even with many available directions. Do not infer double-major rules, direction-specific campus/intake dates, or enrolment eligibility from this list.

Manual edits and archival are protected from later collected imports, with conflicting source proposals retained for review. A successful save proves CRM persistence; distinguish pending/failed website synchronization and separately verify the intended public result before declaring end-to-end completion. Never mark a feedback report resolved when the requested major change is still unavailable or unverified.
