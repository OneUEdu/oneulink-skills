# Language course week tables（语言班周数表）

Read this when a language course (ELICOS, English pathway or bridging program) needs a table that tells a student how many weeks to study before the main course. Use the tools actually exposed by the connection: `course_language_pathways_get` and `course_language_pathways_update`. If they are absent, report the missing capability instead of putting the table in notes or descriptions. The school's list of recognised language courses is a separate record and is edited in the school editor (see [feedback](feedback.md#recognised-language-pathway-feedback)).

The table lives on the language course itself, identified by the school code and the language course's CRICOS code. It has two mutually exclusive forms. A language course uses one form only; saving both is rejected.

## Check recognition and dates

In the accepting school's CRM editor, verify the exact language course, covered main courses, campus, degree, completion conditions and applicable period. Record `jointApplication` and `jointVisa` independently only when documented. Leave unknowns unset. Recognition alone proves neither. Use [the actual intakes and proof dates](courses.md#cross-year-start-dates) to check timing.

For each level or band keep the public source, `verifiedAt` and the published inclusive `validFrom` and `validTo` where established. A verification date cannot supply an effective date. Each entry test can carry its own `validity.months` (1–60) and `validity.before` (application, admission or commencement). Omit validity without evidence. Check the main course's own annual requirements separately.

## Which form to use

| The school's table works like this | Use |
| --- | --- |
| The student starts at the level their score allows and studies each level up to the finishing level; weeks add up (for example Western Sydney EAP) | `languageCourseLevels`（按级累加） |
| The student looks up the destination course's English requirement first, then picks the number of weeks from the score in that band (for example Adelaide PEP 115633M) | `languageCourseEntryBands`（按主课英语线分档） |

If the school's wording fits neither, do not force it into one form. Record the gap and keep the work unfinished. `languageCourseException` (for example `not_accepted`) is independent of both forms and takes priority.

## Entering a band table

An entry band is one destination English line, written as an IELTS overall plus all four skill minimums: listening, reading, writing and speaking. All five are required. When the skills are the same, enter the same number four times (for example 6.5 overall, 6.0 in each skill). When they differ, enter each one as the school publishes it (for example Monash English level B: 6.5 overall, listening 6.5, reading 6.5, writing 6.0, speaking 6.0); a skill may be higher than the overall. Only IELTS destination lines are supported. Each band lists one option per number of weeks, and each option lists the entry scores that qualify for it.

If [IELTS varies by destination](courses.md#ielts-by-destination-program), check each destination separately, including ordinary admission. Never borrow missing skills from another destination. A band is used for a main course only when that route's own structured IELTS requirement has the same overall and the same four skill scores. A school that names its lines as levels (for example Monash English levels A to E) still needs the IELTS line each level stands for; enter it as the main course pages publish it, not the level name.

Transcribe the school's official table row by row. Do not recompute, interpolate or merge rows.

- One entry line per route. A student who meets any one line of an option qualifies for those weeks.
- Two lines of the same test inside one option mean an alternative route (or). Do not merge them into one line.
- A route that looks only at overall and writing fills only those two scores. Leave the other skills empty; empty means not required.
- `weeks` is the total the student studies, including preparatory weeks the school adds first. For example 35 weeks may be 10 weeks of GEAP plus 25 weeks of PEP. Say so in the option note and do not enter only the main-program part.
- Keep each test and scale separate. Use `TOEFL` for iBT 0–120 and `TOEFL_IBT_BAND` for 1–6. Use `LANGUAGECERT_ACADEMIC` and `MET` for those specific products. Only `CAMBRIDGE` can carry `useOfEnglish`. Never convert scores.
- For `DUOLINGO` record published individual skills (`listening`, `reading`, `writing`, `speaking`) separately from integrated subscores (`literacy`, `comprehension`, `conversation`, `production`). Use 10–160 in steps of five. Clarify which set a generic minimum applies to before filling it. Check the connected schema before entering new fields. Use structured entry for details the paste template cannot represent.
- Each band needs `sourceUrl` (the school's public page) and `verifiedAt` (YYYY-MM-DD, the date you read it). A band without both is saved but is not used for planning, so treat the work as unfinished until both are filled.
- Fees are not part of this table. Follow the [structured pricing workflow](courses.md#structured-pricing-workflow) for weekly fees.

### Worked example: Adelaide PEP 115633M

Destination line IELTS 6.5 overall, 6.0 each skill (the source page and the full six-band table are in the card; show only a few rows here):

| Weeks | Test | Overall | Listening | Reading | Writing | Speaking | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 35 | IELTS | 5.0 | 4.0 | 4.0 | 4.0 | 4.0 | includes 10 weeks GEAP, then 25 weeks PEP |
| 20 | PTE | 44 | 36 | 36 | 32 | 32 | |
| 20 | IELTS | 5.5 | | | 5.5 | | alternative route: overall and writing only |

The two 20-week rows are different routes of the same option, so the student needs one of them. The second one leaves listening, reading and speaking empty.

### Worked example: Monash English 076753G

One language course runs three programs. Monash College's page links each to the destination course's Monash English level: Standard for level A, Advanced for levels B, C and D, Advanced Plus for level E. Each program has four 10-week modules, so a student who starts at Module 1 studies 40 weeks and one who starts at Module 4 studies 10. Enter one band per level. Levels B, C and D repeat the Advanced rows under their own destination line. Leave out an option the school says does not apply to a level.

| Band (destination IELTS) | Weeks | Test | Overall | Listening | Reading | Writing | Speaking | Literacy | Comprehension | Conversation | Production |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Level B: 6.5; L 6.5, R 6.5, W 6.0, S 6.0 | 40 | DUOLINGO | 80 | | | | | 85 | 85 | 85 | 85 |
| Level E: 7.0; L 7.5, R 7.0, W 7.0, S 7.5 | 40 | IELTS | 5.5 | 5.5 | 5.0 | 5.0 | 5.5 | | | | |
| Level E: 7.0; L 7.5, R 7.0, W 7.0, S 7.5 | 40 | DUOLINGO | 95 | | | | | 85 | 95 | 95 | 95 |

Level F courses (AHPRA English requirements) take no Monash English pathway: record that on those main courses as a course exception, not as a band.

## TSV paste template (CRM editor)

In the CRM editor for the language course, choose the form 按主课英语线分档, then paste a tab-separated table. The first line is the header. Pasting only fills the form for review; it never saves. Fix every reported row error (rows are numbered) before saving.

```
主课考试	主课总分	主课听力	主课阅读	主课写作	主课口语	周数	考试	总分	听力	阅读	写作	口语	读写	理解	会话	产出	说明
IELTS	6.5	6	6	6	6	35	IELTS	5	4	4	4	4					含 10 周 GEAP，再读 25 周 PEP
IELTS	6.5	6	6	6	6	20	IELTS	5.5			5.5						备选路线：只看总分和写作
IELTS	6.5	6.5	6.5	6	6	40	DUOLINGO	80					85	85	85	85	
```

- One row is one entry line of one option in one band.
- Rows with the same 主课考试, 主课总分 and the four 主课 skill columns form one band. Rows of the same band with the same 周数 form one option.
- Same test twice in the same option means or.
- Columns are matched by header name, in any order. The four Duolingo columns (读写, 理解, 会话, 产出) can be left out when no row is Duolingo. 考试 also accepts 多邻国, Duolingo or DET for `DUOLINGO`.
- Leave a score blank when it is not required. Keep the tab columns aligned: a route without listening, reading or speaking still needs its empty cells.
- 说明 is taken from the first non-empty cell of that option.
- English headers are also accepted: `targetTest targetOverall targetListening targetReading targetWriting targetSpeaking weeks test overall listening reading writing speaking literacy comprehension conversation production note`.
- The old single 主课单项 (`targetMinimumBand`) column is no longer accepted; split it into the four skill columns.

A switch between formats requires clearing the old table with `[]` in the same save. Confirm that scope before switching and record why in `reason`.

## Saving through MCP

Call `course_language_pathways_get` for the exact school code and language course CRICOS, keep its revision, then call `course_language_pathways_update` with `expectedRevision`, a factual `reason` and a stable idempotency key. Send the complete affected array (`languageCourseLevels` or `languageCourseEntryBands`), retaining unaffected rows. For an exception use the **main** course code and its own revision. `languageCourseException` replaces the entire exception on that course. A revision conflict means reread and review, not overwrite.

## Verify after saving

A saved table is not finished until the public result shows it. Public MCP data can lag by up to an hour; when the first read looks stale, check again later before changing anything.

1. Public `get_course` for the language course: the English requirements should list each band, every weeks option and its entry scores, with the source and verified date.
2. Public `get_course` for a main course the language course is recognised for (Adelaide PEP: a 6.5 / 6.0 bachelor such as 115677K): under the recognised language course, the matching year should show the same band as `matched`. If unmatched, check all five scores, applicable periods, source verification, exceptions and publication status. Correct only proven errors, then read back again. Do not add a band the school does not publish.

Compare against the school's table row by row, including the or routes.
