# Course payment, teaching and placement

Read this for payment schedules/deposits（付款清单／首付款）, class schedules（上课时间）, workshop locations（实操地点）or placement hours（实习工时）. Use the tools actually discovered from the current connection: an installed Skill does not upgrade the MCP or backend. If the fields below are absent, report the missing capability; do not send unsupported keys or put the facts in courseInformation/consultationNote instead. Deployment or client discovery may need updating by the normal release process.

Before an authorized edit, establish the exact school/course, evidence year and student category, then call course_get for the complete current values, revisions and campuses. Use an allowed year from crm_context.years that matches the evidence. A personal offer can establish the amounts for that applicant without establishing a generally applicable course price. Confirm the reusable scope; do not publish personal scholarships, payments already made, student names or individual due dates as course defaults. A request to analyze an attachment alone does not authorize editing CRM records.

## Verify a first payment

Use the [structured pricing workflow](courses.md#structured-pricing-workflow) for structured records. For each course verify the actual year, audience and [entry mode](feedback.md#first-payment-by-entry-mode). Check the original school source for each timing and amount. Establish joint application eligibility separately. Never supply a guessed eligibility flag to unlock a restricted option.

1. Read `school_payment_rules_get` and preview the relevant category, year and audience with `school_payment_rules_preview`. For a specific course supply `courseCode`, `entryMode` and the supported selections, including campus, option, weeks, start date and intake key when applicable. Check `requiredContext` before quoting. For structured pricing compare `course_pricing_preview` with the corresponding `optionYear` and supported conditions. Keep missing context unresolved. Only a matched manual list takes priority over a school rule.
2. Read `initialPayment` for the selected option even when `payments` is empty. Preserve currency, items, basis, timing, amount status and gaps. A minimum establishes a lower bound. Explicit deferral means zero on acceptance only. A later schedule may still be unknown. Never add the first payment to the same instalments or infer an amount from prose.
3. On authorised rule edits distinguish `firstPayment.amountVerified` from overall `amountsVerified`. Omission inherits the overall status. For a fixed amount distinguish `amountKind=minimum` from `exact`. If an after-scholarship amount remains unconfirmed, keep that amount open. Do not write budgets or private VET defaults as school rules.
4. Verify the saved preview in the original scope and a neighbouring scope, changing only the date or intake key when applicable. Report each course's own payment. Leave combined totals, deductions and treatment of school-collected insurance to the returned plan.

## Optional payment plans

下列年度付款字段仅用于 `legacy` 课年。`course_get` 显示 `structured` 时，按[正交收费录入流程](courses.md#structured-pricing-workflow)维护人工付款清单。

| Student category | annual field |
| --- | --- |
| Offshore international | offshorePaymentPlan |
| Onshore international | onshorePaymentPlan |
| Domestic | domesticPaymentPlan |
| Online | onlinePaymentPlan |
| VOE | voePaymentPlan |

Each field is independent for the exact selected year and category. Preserve the applicable scope, including `scope.campusIds`, `scope.startDates`, `scope.intakeKeys` and `scope.entryModes` when documented and supported. Omission preserves a plan, null clears it, and an object replaces the **whole plan**, including payments/items/note. Read and merge with the current plan, retaining unrelated valid rows and conditions; do not send a one-row patch that accidentally deletes later installments. Do not copy another year/category into an empty plan.

A plan contains payments in display order and an optional plan-level `note`. Each payment has a required English `label` and fee `items`, plus optional `due` (on_acceptance, before_coe or before_commencement), `dueDate` for a documented exact date, `dueText`, `courseYear` and `isInitial`. The public website shows each payment's label and timing and shows the note when a student expands the payment details. Write public text in English, preserving official names and conditions, and leave extra explanations out by default.

- **`label`**. Use the institution's payment name as written. Omit added qualifiers such as “Indicative” and “(estimated)”. If the institution adjusts fees annually and the amounts from year 2 onward are indicative figures based on current fees, add `*` at the end of labels for year 2 onward and add the matching note below.
- **`dueText`**. Use only the institution's confirmed payment date or trigger for that instalment, such as “On offer acceptance”. Leave it blank when timing is unknown. Keep offer-letter disclaimers, repeated qualifications and personal due dates out of this field. Without `courseYear`, the website uses the first rows with due times or the upfront marker to infer the first semester. Due times on later rows can prevent the per-year totals and “from” price from appearing.
- **`courseYear`**. If the course lasts at least one year and the institution lists payments by term or year, enter the year of study within the course for every payment. Assign deposits and pre-commencement payments to year 1 and group later terms by the institution's schedule. For a three-year, six-semester schedule whose upfront payment covers the first semester, use `1, 1, 2, 2, 3, 3`. Use integers starting at 1 in nondecreasing order. Omit the field from the whole plan for courses under one year, per-subject charges, or schedules that cannot be assigned to course years.
- **`note`**. Leave it empty by default. Use one short statement for an institution-confirmed condition that changes what the student pays or when. If the later-year labels have the star described above, use one matching sentence beginning with `*` and use the institution's name, for example “* Fees from Year 2 onwards are indicative because Example College adjusts fees annually.” Keep internal correspondence, generic disclaimers, other courses' prices and unrelated standard prices out. Record only confirmed instalments, which may consist solely of the upfront payment.

For an offer-acceptance deposit, use the existing isInitial=true upfront-payment marker（首付款）and retain its actual component fees; do not introduce a deposit fee type or an extra deposit item for that same money. Mark only an upfront payment established by the source. It does not add another charge, create a separate deposit amount, establish refundability, or follow automatically from array position.

Items use type=tuition/registration/material/internship/coe/combined/other. Use the source's actual fee meaning: an Application Fee is not automatically a registration fee, and a Digital Access Fee is not automatically materials. Use other with the original English name where no enum matches; combined also requires a name. amountMinor is **AUD integer cents**: AUD 9,800 = 980000. This differs from the legacy numeric tuition/fee fields, which use integer AUD. Zero means explicitly free; null means not provided. Unknown amounts are not zero.

unit defaults to payment (a one-time amount); alternatives are month/week/subject/credit, where amountMinor is the unit price. quantity may be omitted/null when unknown; known quantities are positive, month/week/subject use integers and credit permits up to four decimal places. A credit quantity is not the course duration. For a known item, multiply exactly and round HALF_UP to cents; a unit price without its quantity is not a known installment total. The known item product after rounding and the sum across all payment rows must each fit the safe integer-cent range (at most 9007199254740991); unknown amounts/quantities do not supply a total. Follow the current schema for text and row limits.

Preserve component fees once. An offer's bold total is a check against its listed components, not a fourth item. Do not enter both a combined total and its components as payable items. If an upfront tuition payment is part of a term's tuition, represent the later **balance** using an explicitly quoted balance or exact subtraction from the established same-term tuition and included upfront amount. Do not repeat the whole term tuition after the deposit or subtract an unverified amount. The note rules above cover confirmed inclusion conditions.

For example, a three-year course has a semester schedule, and the institution confirms only the payment due on acceptance. It lists AUD 9,800 in upfront tuition, an AUD 250 application fee and an AUD 100 digital access fee, all due on acceptance. If the source establishes the applicable commencement year and student category and reuse is authorized, record this one confirmed payment.

```json
{
  "payments": [
    {
      "label": "Offer acceptance payment",
      "due": "on_acceptance",
      "dueText": "On offer acceptance",
      "courseYear": 1,
      "isInitial": true,
      "items": [
        { "type": "tuition", "amountMinor": 980000 },
        { "type": "other", "name": "Application Fee", "amountMinor": 25000 },
        { "type": "other", "name": "Digital Access Fee", "amountMinor": 10000 }
      ]
    }
  ]
}
```

The item sum is 1015000 cents = AUD 10,150. Do not store that sum again or overwrite totalTuitionFee with it: upfront tuition does not establish total course tuition. If only an undivided upfront amount is established, one named combined item may express it; do not invent its breakdown. An unknown upfront amount has no numeric summary, and the first unmarked row is not evidence of a deposit. Do not add version, complete, isEstimate, currency, totals or campus fields. This example contains no real course identifier/year and is not an instruction to change records.

Use English for custom item names as well. Read back the saved plan and verify its public display separately.

## Optional annual teaching arrangements

Use annual.teachingArrangements with the annual revision. Its optional general applies to the course, and optional campuses contains only differing arrangements for specific course campuses. Class schedules and workshop lists are optional at both levels; neither is mandatory. Timetables/workshop locations do not set workComponent or prove an internship exists.

Each arrangement may contain classSchedule (English text) and workshopLocations. Resolve the two fields separately: missing/null/blank classSchedule inherits the default; missing/null workshopLocations inherits it, while [] explicitly lists no workshops and blocks location inheritance. An empty default object means no recorded default, not cancellation. Store raw overrides only, not a flattened effective preview.

List each override campusId only once, choosing it from course_get.campuses with isCourseCampus=true. A referenced workshop uses {campusId} for any active location at the same school, even when not a course enrollment campus. These are the returned campus record IDs, not location_key, CRICOS codes or guessed IDs. If no suitable campus record exists, a workshop may instead use {name?,address} with its complete, required official address; this records a workshop, not a new campus or enrollment link. Preserve addresses literally, and do not mix campusId with copied name/address. If campus choices are not returned, do not infer that the course has no campuses.

Illustration only; replace IDs using current course_get records before an authorized write:

```json
{
  "general": {
    "classSchedule": "Monday and Wednesday, 09:00–17:00",
    "workshopLocations": [{ "campusId": 4 }]
  },
  "campuses": [
    { "campusId": 2, "classSchedule": "Tuesday and Thursday, 10:00–18:00" },
    { "campusId": 3, "workshopLocations": [] }
  ]
}
```

Here campus 2 inherits the workshop; campus 3 inherits the default timetable and explicitly lists no workshops. A new object replaces the whole teachingArrangements field, so preserve other valid defaults/overrides and omit GET-enriched campusName and resolved workshop name/address for campus references. Creating campus master records or enrollment associations remains unavailable through these fields; see [school assets](assets.md#campuses-campuses).

## Existing shared placement fields

Use shared.workComponent=Yes/No/null for included/not included/not recorded; the API values are case-sensitive. shared.workComponentHoursPerWeek and shared.workComponentHours accept positive numbers with up to six decimal places or null; preserve source precision (for example, 7.4 hours per week). shared.workComponentWeeks accepts only positive whole integers or null. Zero, negative durations and unknown values are not confirmed work hours; do not invent a replacement or round fractional hours down. They are existing cross-year course fields, not fields inside teachingArrangements. Record only hours/weeks established by the source; do not derive missing hours by assuming an intensive placement schedule. Changing workComponent to No/null requires explicitly clearing any recorded positive hour/week fields in the same shared patch. Do not introduce internship_notes or treat a placement fee/workshop address as proof of work placement.

Use the shared revision for these fields, the annual revision for plans/teaching, and both when changing both groups. An allowed year is still required for a shared-only edit. Read back each intended field and report its saved scope separately from pending website synchronization; follow [saving and conflicts](editing.md).
