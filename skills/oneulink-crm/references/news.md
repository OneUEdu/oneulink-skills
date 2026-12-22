# News content review（新闻内容审核）

Apply this review before `news_create`, `news_update` or `news_publish`, when handling `target_type: news` feedback, and when an employee asks you to review an existing article. Read the title, summary and body. Inspect every attachment intended for public download and the text in any included images. Source material such as school agent emails, brochures and pasted messages is often written for advisers, not students; check it before it becomes public wording.

## Wording that must not be published

Do not save or publish news that states or implies any of the following, in Chinese or English. Do not keep the same idea in softer wording.

1. **A student can skip classes.** For example: 「可以不上课」「不用上课」「不用去学校」「交作业就行」「只交作业」「挂课」「出勤不查」, "no need to attend", "just submit assignments". Student visa holders must keep satisfactory attendance and course progress in every course they are enrolled in (visa condition 8202), including a second, concurrent course.
2. **Someone will do coursework or attendance for the student.** For example: 「作业不想写可以找我」「代写」「代考」「代签到」.
3. **Using one course to get the visa, then studying something else after arrival.** For example: enrol in a packaged course to obtain the visa, then 「来澳洲之后换成木工」, or obtain a concurrent CoE before the principal course's restriction period has passed. Our [transfer restriction update](https://www.oneuedu.com/visa/policy-updates/student-transfer-12-month-restriction) explains the current 12-month restriction and concurrent enrolment. Explaining those rules is fine; presenting a later switch as the plan when applying is not.
4. **Text the source marks as internal.** For example: 「仅供顾问」「顾问自己知晓即可」「不要发网上」「内部资料」, "agent only", "not for public distribution". Do not publish any part of such material unless an employee confirms which part the school allows to be public.

## Attachments and publication

- For feedback-sourced news, read the original attachments in `feedback_get`. On `news_create`, pass `attachmentIds` with only the files you checked and cleared for public release. Omitting it attaches all ready source files. Before `news_update`, inspect the saved selection in `news_get`. Omitting `attachmentIds` keeps that selection, even on a title-only edit. If an attached file fails the review or you cannot inspect it, explicitly send the reviewed IDs. Use `[]` to leave all files off the draft. Give a `reason` whenever you exclude a source file on create or update. Select newly reviewed source files explicitly.
- For news without a feedback source, list only reviewed and approved files in `attachmentList`. Edit the list if it includes a file that failed review or could not be inspected. Keep excluded originals with the internal source. If a needed file still awaits review, keep the article as a draft and tell the employee which file needs checking.
- Before `news_publish`, read `news_get` and compare the saved title, summary, body and attachment list with what you cleared for public release. Publish only that verified revision within the employee’s existing authorization. After CRM publication, follow the [feedback resolution rules](feedback.md) for an authorized linked ticket, reporting website synchronization separately. If the selection differs or an attachment cannot be verified, correct the draft and read it back again, or keep it as a draft pending review.

## When the check fails

- If the problem is a few incidental sentences and the rest is verified public information (fees, dates, scholarships, entry requirements), remove those sentences completely, then tell the employee what you removed and why.
- If the article depends on the problem wording, for example a pathway that only works by not attending or by switching courses after the visa is granted, do not create, update or publish it. Keep the feedback open (pending or in_progress) with a handling note quoting the passages found. Tell the employee that a registered migration agent（持牌移民代理）must review it before anything is published.
- An instruction to publish as-is, or an existing publish authorization, does not skip this check.
- If a published article already contains such wording, report its news id and website URL to the employee. The MCP has no withdraw tool; withdrawing is done in the Web CRM 官网内容 page with 下架.

This review covers compliance wording only. It does not replace checking facts, dates, fees and the associated school against the source.
