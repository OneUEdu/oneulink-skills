# Language course week tables（语言班周数表）

Read this when a language course (ELICOS, English pathway or bridging program) needs a table that tells a student how many weeks to study before the main course. Use the tools actually exposed by the connection: `course_language_pathways_get` and `course_language_pathways_update`. If they are absent, report the missing capability instead of putting the table in notes or descriptions. The school's list of recognised language courses is a separate record and is edited in the school editor (see [feedback](feedback.md#recognised-language-pathway-feedback)).

The table lives on the language course itself, identified by the school code and the language course's CRICOS code. It has two mutually exclusive forms. A language course uses one form only; saving both is rejected.

## Which form to use

| The school's table works like this | Use |
| --- | --- |
| The student starts at the level their score allows and studies each level up to the finishing level; weeks add up (for example Western Sydney EAP) | `languageCourseLevels`（按级累加） |
| The student looks up the destination course's English requirement first, then picks the number of weeks from the score in that band (for example Adelaide PEP 115633M) | `languageCourseEntryBands`（按主课英语线分档） |

If the school's wording fits neither, do not force it into one form. Record the gap and keep the work unfinished. `languageCourseException` (for example `not_accepted`) is independent of both forms and takes priority.

## Entering a band table

An entry band is one destination English line, written as an IELTS overall and an IELTS minimum band for each skill (for example 6.5 overall, 6.0 each). Only IELTS destination lines are supported. Each band lists one option per number of weeks, and each option lists the entry scores that qualify for it.

Transcribe the school's official table row by row. Do not recompute, interpolate or merge rows.

- One entry line per route. A student who meets any one line of an option qualifies for those weeks.
- Two lines of the same test inside one option mean an alternative route (or). Do not merge them into one line.
- A route that looks only at overall and writing fills only those two scores. Leave the other skills empty; empty means not required.
- `weeks` is the total the student studies, including preparatory weeks the school adds first. For example 35 weeks may be 10 weeks of GEAP plus 25 weeks of PEP. Say so in the option note and do not enter only the main-program part.
- Use the school's own scores per test (IELTS, PTE, TOEFL, CAMBRIDGE, OET). Do not convert between tests.
- Each band needs `sourceUrl` (the school's public page) and `verifiedAt` (YYYY-MM-DD, the date you read it). A band without both is saved but is not used for planning, so treat the work as unfinished until both are filled.
- Fees are not part of this table. Language course fees come from its intake offerings.

### Worked example: Adelaide PEP 115633M

Destination line IELTS 6.5 overall, 6.0 each skill (the source page and the full six-band table are in the card; show only a few rows here):

| Weeks | Test | Overall | Listening | Reading | Writing | Speaking | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 35 | IELTS | 5.0 | 4.0 | 4.0 | 4.0 | 4.0 | includes 10 weeks GEAP, then 25 weeks PEP |
| 20 | PTE | 44 | 36 | 36 | 32 | 32 | |
| 20 | IELTS | 5.5 | | | 5.5 | | alternative route: overall and writing only |

The two 20-week rows are different routes of the same option, so the student needs one of them. The second one leaves listening, reading and speaking empty.

## TSV paste template (CRM editor)

In the CRM editor for the language course, choose the form 按主课英语线分档, then paste a tab-separated table. The first line is the header. Pasting only fills the form for review; it never saves. Fix every reported row error (rows are numbered) before saving.

```
主课考试	主课总分	主课单项	周数	考试	总分	听力	阅读	写作	口语	说明
IELTS	6.5	6	35	IELTS	5	4	4	4	4	含 10 周 GEAP，再读 25 周 PEP
IELTS	6.5	6	20	IELTS	5.5				5.5		备选路线：只看总分和写作
```

- One row is one entry line of one option in one band.
- Rows with the same 主课考试, 主课总分 and 主课单项 form one band. Rows of the same band with the same 周数 form one option.
- Same test twice in the same option means or.
- Leave a score blank when it is not required. Keep the tab columns aligned: a route without listening, reading or speaking still needs its empty cells.
- 说明 is taken from the first non-empty cell of that option.
- English headers are also accepted: `targetTest targetOverall targetMinimumBand weeks test overall listening reading writing speaking note`.

Switching a saved language course from one form to the other clears the old table, so confirm with the requester first and record why in `reason`.

## Saving through MCP

Call `course_language_pathways_get` for the exact school code and language course CRICOS, keep its revision, then call `course_language_pathways_update` with `expectedRevision`, a factual `reason` and a stable idempotency key. Send the complete `languageCourseEntryBands` array; an empty array clears the table. A revision conflict means reread and review, not overwrite.

## Verify after saving

A saved table is not finished until the public result shows it. Public MCP data can lag by up to an hour; when the first read looks stale, check again later before changing anything.

1. Public `get_course` for the language course: the English requirements should list each band, every weeks option and its entry scores, with the source and verified date.
2. Public `get_course` for a main course the language course is recognised for (Adelaide PEP: a 6.5 / 6.0 bachelor such as 115677K): under the recognised language course, the matching year should show the same band as `matched`. If it says no matching band, the main course's structured IELTS (overall and every skill) differs from every band. Fix the main course's IELTS record or report that the table has no band for it; do not add a band the school does not publish.

Compare against the school's table row by row, including the or routes.
