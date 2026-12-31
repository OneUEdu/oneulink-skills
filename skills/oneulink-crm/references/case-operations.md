# Work on OneULink Channel cases

For school GS drafts, follow [the GS workflow](school-gs.md). Saving a draft has its own preview and confirmation. It does not authorize a note, email or signature.

Resolve the case with [case reads](cases.md). Use only actions in the live tool schema. Querying or reviewing a case does not authorize a change.

## Case notes and follow-up

Case notes and replies are visible to the agency, just like comments added on the case page, and may appear in the history of later comment notification emails. Keep staff-only information out of them.

For an authorized case note/reply or pending/read/mute change, get the current case `version` from `case_read`, then call `case_internal_update` with `expected_version` and a new UUID `request_id`. When applying several authorized changes to the same case, use the `version` returned by each successful operation for the next one. Reuse the same ID and identical arguments when retrying the same request.

- `add_note`: pass `text`; for a reply, use the same-case comment ID as `reply_comment_id`. The summary already provides the latest comment ID and text; read `comments` when an older or different target needs to be located. For mentions, read `contacts` and use the member ID from a returned `staff:<company>:<member>` contact as an integer in `mention_ids`. Do not guess a colleague's ID from their name. This creates a case comment; adding the note does not itself send a customer email.
- `set_pending` and `set_mute`: pass the requested boolean `enabled`.
- `mark_read`: requires no `enabled` field.

These actions use the employee's existing authorization directly. Report the committed result; if the case version changed, read the current state before deciding whether the requested change still applies.

## Attachments and email

Use `case_action_preview` for `attach_existing_files`, `upload_file` or `send_email`. Show the returned case name, text, attachments or upload destination, and actual recipients/CC when applicable. Wait for the employee to approve the displayed preview, then call `case_action_confirm` with that `preview_id`. An expired or changed preview needs a fresh preview and approval.

- **Existing attachments:** get string `file_ids` from same-case records. `attach_existing_files` attaches them to a case comment visible to the agency; optional `reply_comment_id` must come from that case.
- **New file:** read the user-selected local file and compute its byte size and lowercase SHA-256. Preview `upload_file` with `text` and `file: {name, size, sha256}`. The server chooses the case-comment attachment destination, which is visible to the agency. The text supplied for attachments or email also appears in the case comments. Single-file limit is 20 MiB; supported upload types are PDF, Office, CSV, TXT, JPEG, PNG and WebP.
- **Email:** read `case_read(section="contacts")` and use a returned `recipient_id`; pass `subject`, `text`, optional same-case `file_ids` and `cc_group`. Recipients follow the existing Channel contact rules. Display the resolved email addresses from the preview; do not substitute a customer's profile email for a permitted recipient.

After upload confirmation, `awaiting_upload` means the file still needs to be transferred. Use the returned HTTP method, URL and headers to send the user's original bytes with curl or Python. Claim upload completion only after HTTP 200 returns `status: "ready"` and `file_id`. Read the tool's instructions rather than inventing OSS paths, credentials or a local uploader. If the client cannot access the file or make HTTP requests, use the case CRM upload entry.

If a confirmation includes `follow_up`, distinguish the saved main operation from the failed or blocked follow-up. Explain the returned message; do not create another preview to repeat a completed binding, invoice or workflow change. Read `deliveries` for later notification outcomes. Notifications whose permissions, recipients or settings changed after approval are blocked while the saved case change remains.

For email, a `queued` result means the delivery was registered. Read `case_read(section="deliveries")` to check the result. Keep queued, sent, blocked and unconfirmed outcomes distinct; an uncertain delivery is for the employee to verify before another send.

If confirmation returns 503 or an unknown outcome, stop submissions in that turn and report whether execution was `not_started` or `unknown`. If the employee asks to retry, reuse the same preview ID while valid. Do not create a new preview to bypass an uncertain result.

## Workflow, file changes, invoices and resend

For an explicit request to advance or complete a resolved case, generate the preview directly; the server checks workflow requirements. Read a summary when context is needed. Do not scan every form, file and timeline entry as a substitute for that check. When the employee asks for a materials review, perform that review separately.

These six actions also use `case_action_preview` followed by employee confirmation and `case_action_confirm`. Show the case name and concrete returned effects before requesting confirmation. An initial instruction to perform an action is not approval of an unseen preview.

- `step_next`: pass only `case_id` and `action`. The server locates the current step, checks its requirements and previews the next step. A final advance can complete the whole case; show that effect. If the step would perform an unsupported submission, explain the returned reason and provide the CRM link.
- `case_complete`: completes the entire case, including existing point settlement and completion callbacks. Do not interpret it as completing one selected step. Show the returned affected workflow and notifications, including any existing departure-handbook email, configured completion messages or conditional simulation-mismatch reminder. Explain conditional notifications as conditional. A committed case completion does not prove those background notifications have been delivered.
- For the other four actions, first read `case_read` with `section: "actions"` and the desired `action`. Use returned references exactly; do not infer them from file IDs, names, email addresses or task IDs.
- `file_properties_update`: use `file_ref` and only the requested `classification` and/or boolean `is_valid`. Choose a classification from the returned list. The options include invalid files so they can be restored. This changes case file classification/validity, not arbitrary document contents or customer fields.
- `file_bind_step`: use a same-case string `file_id` and returned `binding_ref`. Supply the typed `material` fields required for that target. Ask for missing facts instead of guessing. Binding to visa, CoE, Offer or insurance may update customer records and trigger the existing workflow notification; show those effects. If `payment_record` is present, display its amount and date as a new CoE payment record; it does not charge money. Attaching a file to a comment does not bind it to a step.
- `create_bill`: choose a returned `template_id`; pass the instructed currency, tax rate and fee `items`. Each item has `label`, decimal-string `price`, `tax_included` (`Including`, `Excluding`, `No Tax`), and optional percentage `surcharge`. Show calculated tax/total and who the invoice is issued to. Creating an invoice does not itself send an email.
- `resend_email`: pass returned `mail_ref` only, in addition to case/action. Show the original subject, body, recipients, CC/BCC and attachments. It replays that original email; use `send_email` for a changed message. A comment email resend is different from notifying an assigned staff member again. Check `deliveries` after queued confirmation; do not describe queued or unconfirmed as delivered. A `sent_mode: "mock"` result is a test send and did not send a real email.

Reuse the same preview ID for a retry authorized by the employee. If confirmation is expired, its target/configuration changed, or the result is unknown, follow the existing stop/re-preview rules above. Never create a fresh preview to bypass an uncertain execution.

## Immi draft changes

For an explicit instruction to start or change an Immi draft, read `immi_tasks` first. Use the employee's own instructions and, for an existing draft, the matching original task `id` and observed `data.revision`. Resume or retain a manual value only on explicit instruction. If a newer input is unresolved, explain its state before suggesting a retry. If the outcome is unknown, check the original operation before retrying. An authorized retry of the same request must reuse the original request ID and identical arguments. On a version conflict, read again without replaying the change.

Use the matching option's `visaType` as the write value. For example, the option labelled `820 申请人 Stage 1` returns `820 Partner Visa`.

- On Channel use `case_internal_update` with `case_id`, `action=immi_task`, `expected_version` from the case read's `version`, `request_id`, `text` and `visa_type` from `details.options[].visaType`. For an existing draft also include `task_id` and `task_version`. The `visa_type` must match the original draft.
- On an agency connection use the exposed `action_execute` with `companyId`, `caseId`, `action=immi_task`, `requestId` and `changes.text`. For a new draft include `changes.visaType` from `options[].visaType`. For an existing draft include `changes.taskId` and `changes.taskVersion`. CRM takes the visa type from that task, and any supplied `changes.visaType` must match it. Omit `expectedVersion` for the agency draft action.

Follow an agency delivery hint only when the employee explicitly asks to send the matching review copy. Sending requires a `send_immi_review` preview and explicit confirmation of that preview. Draft work carries no authorization for delivery, handover, payment or lodgement.

## Current boundaries

For other Channel case actions, the existing restrictions on case creation, form changes, branch operations, comment PDF and attachment ZIP generation, submission to OneULink, schools or Home Affairs, closure/transfer, and new ImmiAccount or VEVO queries still apply. Existing saved results can still be read.
