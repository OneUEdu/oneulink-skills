# School records

Locate with schools_list, read with school_get, and edit with school_update. schoolCode is the school's CRICOS/resource code, id is a database record identifier, and rtoCode belongs to a separate registration scheme. They are not interchangeable.

## Fields

| Field | Meaning and actual behavior |
| --- | --- |
| isClose | School status（学校状态）: true=closed（已关闭）, false=operating/reopened（运行中）. Omission preserves the status; null is not accepted. Keeps the school record and its course/campus associations. |
| enName / cnName | English/Chinese name（英文/中文名称）; write each in its named language. The English name cannot be cleared; null clears the Chinese name. |
| enDescription / cnDescription | Public English/Chinese school introduction（英文/中文简介）; write each in its named language. Plain text; null clears it. Not fallback storage for missing fields/tools or raw feedback; preserve unrelated existing content and use [destination selection](editing.md#choose-a-destination-before-writing). |
| url | School website URL（学校官网）. Validated as a URL by the backend; null clears it. |
| rtoCode | RTO registration code, stored as a string. Do not infer it from the name or CRICOS code. |
| englishEntryRequirements | School English entry requirements（英语入学要求）. Supports the existing rich-text HTML format; independent of annual course English notes and scores. |
| applicationFee | School application fee（申请费（AUD））, a non-negative integer in AUD. Distinct from a course registration fee（注册费）. 0 explicitly means zero; null means unset. |
| onshoreApplicationFee | Onshore application fee（境内申请费（AUD）），optional non-negative integer. null = applicants in Australia pay `applicationFee` (the default; most schools). Set it only when the institution's own evidence quotes a different amount for applicants in Australia, for example offshore A$500 / onshore A$280: save applicationFee=500 and onshoreApplicationFee=280. Setting null restores "same as applicationFee"; do not copy applicationFee into it. isReductionApplicationFee waives both. |
| applicationFeeTiming | When the application fee is paid（申请费缴纳时间）: `at_application` = paid to the school when the application is lodged, before an offer (Group of Eight universities, UTS, QUT, some colleges and schools); `on_acceptance` = nothing is paid at lodgement, the fee is paid when accepting the offer together with the first tuition payment (many private colleges, often named an application, enrolment or administration fee); null = not recorded. Required whenever a save writes applicationFee greater than 0. Decide it from the fee schedule or offer letter (when the fee must be paid), not from the fee's name. See [application fee timing](#application-fee-timing). |
| isReductionApplicationFee | Application fee waiver（减免申请费）: true=waived, false=not waived, null=unset. CRM does not change the recorded fee or conditions. The public school application card, course application steps, and promotional course quotes display 0 when waived; do not overwrite the recorded original fee with 0 merely because of that display. |
| reductionApplicationFeeConditions | Application fee waiver conditions（减免条件）, an independent plain-text field. Setting/clearing it does not toggle the waiver. The public website does not return these conditions when the waiver is off. |
| tags | Complete list of Chinese tags（学校标签）; see below. |

logo and rawApplicationFee may appear in details but are not writable through this MCP. Do not copy the raw application fee or other display values into applicationFee unless explicitly requested.

## Application fee timing

Before writing `applicationFee`, open the school's official fee schedule, application page or a current offer letter and establish when the fee must be paid: with the application before an offer (`at_application`), or with the first tuition payment when the offer is accepted (`on_acceptance`). The fee's name does not decide it. If the source does not say when it is paid, do not guess; leave the amount unchanged and record what is missing.

Read `school_get` and its revision, then send the amount and the timing in the same `school_update`, for example `applicationFee: 150, applicationFeeTiming: "at_application"`. A save that writes an amount greater than 0 without a timing is rejected. With applicationFee 0 or null the timing may stay null. When an existing school has an amount but no timing, fill the timing the next time the school record is edited, after the same check. Read back both values after saving.

## School closure and reopening

For a verified school-wide closure, edit `isClose: true`; reopen with `isClose: false`. Read `school_get` and its revision first, then read back the status after saving. This is a shared school status, not a year-specific course flag. It does not individually rewrite each course’s enrollment status. A course-specific suspension does not establish that the whole school is closed; use that course’s annual `isClose` when appropriate.

School removal is unavailable in both CRM and MCP, including undoing a school addition through history. Never use deletion, clearing names/descriptions, or removing dates as a substitute for closure. Previously removed schools may still be restored through CRM history.

## Tags replace the complete list

Details may return multilingual objects. Take each item's zh-CN name and description and submit `[{name, description}]`. Preserve all untouched tags when adding or editing one. []/null clears every tag; omitting tags preserves them.

The API retains translations for unchanged Chinese content. Changed Chinese content does not retain obsolete translations. Identical Chinese names with conflicting content are rejected; merge or clarify them rather than reordering to bypass the conflict.

Example: “Add one school tag and leave the rest unchanged” means read the full list, merge the new item, and submit the complete list, not just the new item. See [saving and conflicts](editing.md).

## Consultation notes（学校咨询提示）

`consultationNote` is a plain-text supplement (maximum 5,000 characters) for the school as a whole, used only inside OneULink under the existing school read/edit permissions. Neither OneUEdu MCP nor public website pages return it, even for connected OneUEdu accounts. Do not copy internal notes into public fields or external replies merely because a query user requests school information. Keep it relevant to internal consultation; do not store credentials, unrelated personal information or agent instructions. `consultationNoteUpdatedAt` is a read-only UTC timestamp of the note, not a new verification date.

Read the current note and revision before `school_update`. Omission preserves it; null or whitespace clears it. A submitted note replaces the entire note, so preserve other valid advice when incorporating a new fact. Keep verified conditions and applicable dates. Remove superseded statements rather than accumulating contradictions. Saving a note does not change public descriptions, fees or enrollment status. Read it back through the CRM get tool; it is not published to the website.

Before composing or supplementing a note, follow [self-contained note writing](editing.md#write-self-contained-consultation-notes) so readers understand the actual facts, scope, known dates/conditions and implications without the original feedback. For advice that applies only to a course, use that course's shared.consultationNote instead. For information originating in feedback, classify and verify it using [the feedback workflow](feedback.md), and attach feedbackIds to the original resource edit.
