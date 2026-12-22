# Awesonix Mail release notes for administrators

This file lists every version with its upgrade steps, commands, and operator-facing changes. The web app and the phone app show a shorter changelog for users, in `CHANGELOG.USER.md`.

## 0.119.4 — The Unraid template takes its icon from the public repository · 2026-12-22 (Development)

- **Upgrade steps.** There are none. This version has no migration and changes nothing on the server.
- **Icon address.** The Unraid template and the store profile now load the app icon from the public repository on GitHub. An automated request from the Unraid store says that it will soon stop showing images from hosts that are not on its approved list. The new address works after a public release contains this version.
- **Existing containers.** A container that you already created keeps the old icon address, and that address still works. The paths, ports and settings of the template do not change.

## 0.119.1–0.119.3 — Rule history is kept for 7 days, and the old history is removed · 2026-12-21 (Development)

- **Upgrade steps.** Back up the database first. This version deletes data permanently, and a restore from the backup is the only way back. Then start this version. It applies migrations 208 (`arrival_prune_index`) and 209 (`arrival_limits`). Two minutes after the start the server begins to remove rule history older than 8 days, old finished work and old apply jobs. It does so in small batches, with a pause after each one, once an hour. The first runs remove the existing old data, and they take many minutes when the history is large. Nothing is removed until the one-time job of 0.119.0 that fills the last-matched dates of the rules has finished. Update the phone app and the web app together with the server: both history views now read `windowDays`.
- **Migration 208 (`arrival_prune_index`).** It adds the index `ix_mail_arrival_prune` on `sync_mail_arrivals (work_state, updated_at)`. Rollback drops the index and loses no data. Rows that the prune already deleted do not return.
- **What is removed.** Every history row of a rule older than 8 days, whatever its outcome. Completed incoming-mail records older than 8 days, with their action receipts. Finished, superseded and stopped apply jobs older than 8 days, with their receipts and waiting rows. The owner sees 7 days. The eighth day is a margin that is kept and not shown.
- **What stays.** Failed, pending, claimed and quarantined incoming-mail records. Records that are still needed to find a mail again after a restart. The receipts of explicit rule runs (`local_mail_filter_effects`). The last-matched date of every rule, the rules themselves, and every open apply job.
- **A mail is never handled twice.** The server skips every mail UID below the committed incoming-mail cursor of its folder. A replay of an old mail change, after its record was removed, therefore creates no second record and does not run the rules again.
- **Explicit runs after the prune.** Run now and Apply to the inbox decide from the rules and the mail, not from the history. A mail that still matches and sits in the inbox moves again. A mail that an earlier rule filed stays where it is.
- **History views.** `GET /api/mail/filter-rules/audit` (version 2) and `GET /api/companion/v4/settings/mail-rules/history` (version 1) answer `windowDays` (7) and return rows from the last 7 days only. The web history dialog and the phone history screen say "Rule history is kept for 7 days."
- **Completed records keep no rule list.** A completed incoming-mail record no longer holds the frozen rule list. The first run empties the list of the records that already hold one (marker `arrival-rules-cleared`), without changing their age.
- **How to read the log.** Each run writes two lines: `retention-dry-run history=<n> arrivals=<n> effects=<n> jobs=<n> receipts=<n>` before it deletes, and `retention-removed history=<n> arrivals=<n> effects=<n> jobs=<n> receipts=<n>` after it. Compare them by hand: the removed counts equal the dry-run counts. The same counts and the cut-off are stored in the row `history-retention` of `local_mail_maintenance_markers` (`progress`). A line `retention: waiting for the rule activity backfill` means the one-time job of 0.119.0 has not finished, and nothing was removed.
- **Rule engine cost.** A mail is sorted by 200 enabled rules in well under a second on the test machine (5.7 seconds before; the design aim is under 10 seconds). The engine writes no history row for a rule whose conditions did not hold: rows of earlier versions stay until the prune removes them, and no view counted them. It skips a run of such rules in one database step instead of one transaction for each rule, and it folds the sender, subject and body of a mail once for all rules. A rule that acts, is skipped by placement, is blocked or fails still leaves its row. No migration is needed.
- **Claim renewal.** The engine holds one incoming mail for 60 seconds. Each step now extends the hold when less than 30 seconds are left, so a long list of rules cannot lose it by time. When another worker takes the mail over, the engine stops and writes one log line, `rule-claim-lost arrival=<id> position=<n> account=<id>`. The line holds identifiers only, never an address, a subject or a body.
- **Blocked is not failing.** A rule whose conditions held but whose action a mailbox refused by policy (for example a mirror-only mailbox) is shown as blocked and no longer as failing. In the rule health, `failures7` counts the mails where the rule failed, and the new `blocked7` counts the mails where the mailbox refused the action. `blockedReason` is `read-only` (the newest blocked row has detail `mailbox-read-only`, or an older row while every mailbox of the owner is mirror-only) or `other`; it is absent without blocked mails. The engine and the apply job now write the history detail `mailbox-read-only` for a mirror-only refusal. Rule list version 3 and phone configuration version 2 stay: both fields are optional additions, and an older server is still read. The Failing filter and its count read `failures7` only. The web and phone rows show a lock flag, and the details show "N mails blocked in the last 7 days". The text of the failing flag no longer says "or was blocked".
- **Group by.** The Rules page of the web app and the phone app groups rules by None, Target folder or Sender domain. This is a change of the apps only: no server field, no route and no migration changes, and the choice is not stored on the server. The web address keeps the choice (`group=folder` or `group=domain`).
- **Migration 209 (`arrival_limits`).** It adds the counters `action_attempts` and `wait_started_at` to `sync_mail_arrivals`. Rollback drops both columns. It loses only the two counters: a mail that was waiting for its body or retrying an action starts counting again, and no rule, mail or history row changes.
- **A mail never waits for ever.** A rule action that keeps failing is tried 10 times, after 5, 10, 20, 40, 80, 160, 320, 640 and 900 seconds. The tenth failure records `failed` with the detail `retry-limit` in the rule history, writes one log line, and the engine goes on with the next rule. A mail whose body does not arrive within 24 hours records `failed` with the detail `body-wait-limit` for the rule that needs the body, and later rules that need the body fail at once. Rules that need no body run as before. The log line is `rule-limit-reached arrival=<id> rule=<id> position=<n> reason=<retry-limit|body-wait-limit> attempts=<n> account=<id>`: identifiers and counts only. The web and phone history say "The action kept failing, so the rule gave up after 10 tries." and "The mail body did not download within 24 hours."
- **At most 1000 rules.** Every way to create a rule refuses rule 1001: the web editor and its duplicate, the offer confirm (`not-saved`, reason `rule-limit`), the explicit save of a mail rule, the phone command `mail_rules.create` and a settings restore. Deleted rules do not count, switched-off rules do. Two creators at 999 rules cannot both succeed: the server counts after it takes the lock of the owner's rule collection. The web answers HTTP 409 with the code `rules.limitReached` and the parameter `limit`. The phone gets a rejected receipt of class `invalid` whose result is `{"code":"rules.limitReached","limit":1000}`; no new error class and no change of the receipt table. A settings restore that would give the owner more than 1000 rules (the rules the owner has plus the rules of the backup that the owner does not have) is refused whole before it writes anything: HTTP 409 with the code `settings.restore.ruleLimit`.
- **Owners with more than 1000 rules.** Data from earlier versions may hold more. The engine takes the first 1000 rules by position and never fails on the count. It writes one log line for each owner and process: `rule-count-over-limit owner=<id> count=<n>`. Sync, the phone configuration read and the web list do not fail. Delete rules to get below the limit.
- **Reordering 1000 rules.** The web and the phone accept a complete order of 1000 rules (the ids are about 67 KB; the web request about 170 KB). The web route reads up to 512 KiB, the phone command and the server patch and result limits are 128 KiB, and the order limit is 1000 on both.
- **Rule from a mail at the limit.** The explicit save of a rule from a mail (web and phone) answers `409` with the code `rules.limitReached` and the parameter `limit`. The dialog shows "You can have at most 1000 rules. Delete a rule before adding another." and no longer calls the save uncertain. The refusal is remembered for the confirmation, so a retry gets the same answer; correcting the draft starts a new confirmation. The phone error type now carries the error code.
- **Phone configuration version 2.** The phone configuration read has answered `"version":2` since 0.119.0. A phone app from before 0.119.0 reads version 1 only and refuses version 2. Update the phone app with the server.
- **Not changed.** The rule engine decides as before: the same rules match the same mail, in the same order, with the same stops and waits. The rules that already exist keep their order and their revision.

## 0.119.0 — Rule search fields, rule health and a last-matched date on the server · 2026-12-21 (Development)

- **Upgrade steps.** Back up the database, then start this version. It applies migration 207 (`rule_activity`). After the start, a one-time background job fills the last-matched date of each rule from the stored rule history. It runs in small batches, does not slow the mail work, and continues where it stopped if the server restarts. Update the phone app and the web app together with the server: the rule list and the phone configuration change version (see "Rule list version 3").
- **Migration 207 (`rule_activity`).** It adds the tables `local_mail_filter_rule_activity` (one last-matched date for each rule) and `local_mail_maintenance_markers` (the progress of the one-time job). Rollback drops both. It loses the last-matched dates and the progress of the one-time job, and the job runs again on the next start of an upgraded server. Your rules and their history do not change.
- **Rule list version 3.** `GET /api/mail/filter-rules` answers `{"version":3,...}`. It carries `collectionRevision`, `ruleLimit` (1000), `historyDays` (7), `serverNow`, the open and recent apply `jobs` and, for each rule, `search` (name, senders, domains, subject words, keyword groups and the target folder name) and `health`. The fields `lastOutcome`, `lastDetail` and `lastRunAt` are gone from the rule. The phone configuration, `GET /api/companion/v4/settings/mail-configuration`, answers `version` 2 with the same additions. Older web and phone builds do not read these versions.
- **Rule health.** `health` has `matches7` (mails the rule matched in the last 7 days), `failures7` (mails where the rule failed or was blocked in that time), `lastMatchedAt` (of any age, absent when the rule never matched), `waitingFolder` and `openJobId`. Counts use one mail once, even when it was seen under two revisions of the rule. A mail whose body never came, whose body was not available, or whose rule could not be read counts as a failure and not as a match.
- **Last-matched date.** The mail engine stamps the rule when it selects the rule for a mail. The apply job stamps the rule for each mail it matches, in the same transaction as the move. A later stamp is never replaced by an earlier one. Changing a rule does not change its date. The one-time job fills the date for rules that matched before this version.
- **Missed mails.** New: `GET /api/mail/filter-rules/{ruleID}/missed` and `GET /api/companion/v4/settings/mail-rules/{ruleID}/missed`. They list up to 200 mails of the last 7 days that fit the sender of a rule but that the rule did not match, each with the conditions it failed. A rule without a sender condition answers `reason` `no-sender-condition` and no mails. The read stops after 5 seconds and then `exact` is false.
- **Rules page and missed mail.** The web app and the phone app get a Rules page with search, filters, "Group by" (added in 0.119.1), a position control and the health of each rule. A rule that misses some mail of its sender now shows that mail and the failed conditions in its details. Such a rule is neither failing nor idle: open it to see why.
- **Phone app and server together.** The phone configuration answers version 2 from this version. A phone app from before 0.119.0 refuses it and shows a rules error. Update the phone app with the server. Before 1.0.0 there is no compatibility layer.
- **History details.** The history of a rule now records `rule-invalid` (the rule could not be read, so it was skipped for the mail) and `body-unavailable` (the mail body is not on the server) in place of `arrival-failed-after-0-actions` for these two cases. Older rows keep the old text, so the counts of the last 7 days may include them as matches until they age out.
- **Not changed.** The rule engine decides as before. The rules that already exist keep their order and their revision.

## 0.118.0 — Truthful rule offers, counted suggestions, and one background job that applies rules to the inbox · 2026-12-20 (Development)

- **Upgrade steps.** Back up the database, then start this version. It applies migration 206 (`apply_jobs`). Update the phone app and the web app together with the server: the offer answers and the rule run outcome change shape (see "Offer contract version 2" and "Run outcome"). A phone app of an earlier version is not written for them.
- **Migration 206 (`apply_jobs`).** It adds the tables `local_mail_apply_jobs`, `local_mail_apply_job_receipts` and `local_mail_apply_job_waiting`. Rollback drops all three. It loses every stored job, its progress, its counts and its receipts, and the list of mails that wait for a body. Mail that a job already moved stays where it is, and your rules do not change.
- **Offer contract version 2.** `GET /api/mail/messages/{id}/filter-offer` and the phone route answer `{"version":2,"offer":...}`. The offer state is one of `offered`, `folder-pending`, `folder-failed`, `rule-moved`, `rule-running`, `rule-matches` and `rule-fails`. The old states `rule-exists` and `applied` are gone.
- **What the offer says.** A mail that a rule already moved is `rule-moved` and shows no offer. A mail that a rule is still moving is `rule-running`. This includes a mail that an open apply job has not examined yet, and a mail whose arrival is still being handled. A mail that an existing rule would move is `rule-matches`, and it says whether "Run now" can still move it (`runnable`) or whether the rule waits for the message body (`bodyPending`). A sender rule that does not match is `rule-fails`: the offer names every condition that failed, with the exact term. The web app and the phone app then offer "Widen this rule" (the same rule without those conditions, opened in the rule editor) or "New rule".
- **Saving.** `POST` on the offer answers `result` `saved` or `not-saved`. A `not-saved` answer has a `reason`: `covered`, `folder-pending`, `folder-failed`, `rule-limit` or `invalid`. It saves nothing. A saved answer carries the new rule, the offer after the save, and `applyState` (`not-requested`, `started` or `failed`). When apply was ticked and a job started or joined, the answer also carries the `job`. The dialog origin no longer counts as coverage.
- **Sender-only defaults and suggested names.** The draft of a rule offer starts with only the sender condition ticked. Each suggestion (a subject word or group, a newsletter condition) shows how many of the sender's stored mails it keeps, so a person sees the effect before ticking it. Counts use one copy for each Message-ID, leave the Bin out, and read mail whose body is still missing as pending. A count that is not exact is a lower bound. The draft, the explicit-rule draft and its preview return a structured `suggestedName` and no longer return `nameMessage`. The web app and the phone app build the rule name from it, and the name follows the ticks until the person types one.
- **Counts.** The number of mails a rule would reach is exact: one copy for each Message-ID, Bin left out, read in pages of 200 within 5 seconds. If the time runs out, the count is a lower bound and `exact` is false.
- **Apply job.** Applying a rule to existing mail is now one background job for each target (one rule, or all rules). It walks the Inbox only, whatever its size, and does not stop at the newest 1000 mails. A rule never moves mail out of another folder. A mail that you moved back to the Inbox by hand moves again when it still matches. A mail that an earlier rule already filed is left alone. A job moves mail through the same action path as the incoming rule engine and writes one receipt for each mail action, so a crash or a restart counts every mail once.
- **One job for each owner.** An owner has at most one running job. A start for a target that already has an open job returns that job (`joined`). A start for a target with a stopped job replaces it. The owner can stop a job and resume it from where it stopped. It also stops after five failed batches in a row (reason `errors`), or when the rule waits for its folder. A rule that you change or delete ends its job. A mail that waits for its body is held for up to 24 hours and then counted as not moved. A job survives a server restart and continues from its stored position.
- **Auto-bin dates.** When a rule sets an Auto-bin date, the job sets the date and counts it (`autoTrashSet`). Only mail that gets a date counts. The job keeps starred mail and mail with a manual date as it is.
- **Apply on save.** The rule dialogs and the rule editor tick "Apply to mail in the inbox" by default, show the count before saving, and set no limit. The old "save and apply" confirmation is gone. Saving with the box ticked starts one job after the rule is written. The rule stays saved if the job cannot start (`applyState` `failed`), and the editor offers "Run now".
- **Dry run.** `POST /api/mail/filter-rules/dry-run` counts what a rule would do without writing: mails to move, Auto-bin dates, mails left alone and mails that wait for a body. The editor shows the counts before saving. The counts equal the later job result, except that the dry run ignores the manual and starred state of a mail, which the job keeps.
- **Apply job API.** New: `POST /api/mail/filter-rules/{ruleID}/run` (answers `202` with `{"version":3,"job":...,"joined":...}`), `POST /api/mail/filter-rules/run` (Run all), `GET /api/mail/filter-rules/apply-jobs`, `GET /api/mail/filter-rules/apply-jobs/{jobID}`, `POST .../apply-jobs/{jobID}/stop` and `POST .../apply-jobs/{jobID}/resume`. A job has the state `queued`, `running`, `waiting-body`, `stopped`, `finished` or `superseded`, and carries counts for the mails examined, matched, moved, left alone, waiting and failed. The list holds open and stopped jobs, and jobs that ended in the last 24 hours. A refused start or resume answers `409` with `mail.applyJob.ruleChanged`, `mail.applyJob.ruleWaiting` or `mail.applyJob.ruleDisabled`. An unknown job answers `404` with `mail.applyJob.notFound`.
- **Run outcome.** The old explicit run, which walked at most 1000 mails and answered with counts, is retired. `POST /api/mail/filter-rules/{ruleID}/run` now returns at once with the job and no longer waits for the moves. The phone operation `mail_rules.run` keeps its name and its proof of the owner, and its stored outcome is `{"jobId":...,"joined":...}`. The phone reads progress from `GET /api/companion/v4/settings/mail-rules/apply-jobs` and `.../{jobID}`. Stop and resume are online only, and a read-only phone does not offer them. "Run now" on a rule now cleans up older Inbox mail too, not only the newest 1000.
- **Phone.** The phone app of this version shows the seven offer states, "Widen this rule" and "New rule", the sender-only draft with its counts, the apply tick with the dry run in the rule editor, and apply progress with stop and resume. It needs this server version. The history of a rule shows "job actions accepted" for the mails a job moved.
- **Not changed.** The rule engine decides as before. The explanation of a rule is computed from the same evaluator, and a test compares every outcome with it. The rules that already exist keep their order and their revision.

## 0.117.0 — Invitations, self sign-up, password reset, account deletion and AI presets · 2026-12-08 (Development)

- **Upgrade steps.** Back up the database, then start this version. It applies migrations 196 to 205, and self sign-up stays off. Set the server address and test the sender in the System email panel. Review or replace the default terms and privacy texts before you open sign-up. Check `AWESONIX_MAIL_TRUSTED_PROXIES` (see "Client address and proxies" below).
- **Three registration switches.** Administration shows three switches: invitations, self sign-up, and "self sign-ups need approval". You can also set a user maximum from 1 to 100000, or none. The maximum limits self sign-up only. Accounts that you create, and invited accounts, ignore it. A waiting account counts for the maximum.
- **Save rule and fallback.** Self sign-up without approval needs a working system email sender. The page refuses to save that combination until one works (`409 registration.senderRequired`). If the sender stops later, new sign-ups wait for approval and Administration shows a notice. Your saved switches do not change.
- **Migration 196 (`registration_switches`).** The update never switches self sign-up on. The stored mode `disabled` turns invitations off, and `invitation` turns them on. The modes `approval` and `public` turn invitations off and show a notice that self sign-up must now be switched on explicitly. An administrator can dismiss the notice. The approval switch is on in every case.
- **Old mode column.** The `mode` column stays as the projection of the switches, and the server rewrites it at every start. Self sign-up with approval gives `approval`, and self sign-up without approval gives `public`. Otherwise invitations on gives `invitation`, and all off gives `disabled`. Older releases and older phone apps read that value.
- **Registration API.** New: `GET` and `PUT /api/admin/registration`, `POST /api/admin/registration/notice/dismiss`. `GET /api/admin/registration-policy` stays readable (legacy mode). `PUT /api/admin/registration-policy` answers `410 registration.modeEndpointRetired`. The phone overview keeps `registrationMode` and adds a `registration` object that older phone builds ignore.
- **System email.** Administration has a System email panel. Choose one of your own mailboxes, or enter SMTP details. Enter the server address that people use to reach this server, and send a test message. Open the link in the message to prove the address. The SMTP password is stored sealed like other mail secrets, and no route returns it.
- **Sender state and health.** The panel shows the state: unset, unproven, working, failing, or lost. A failed test, or three failed sends in a row, mark the sender as failing. A refused login counts as three at once. A refused recipient or message never counts. A working send ends the failure.
- **Mail budgets.** A budget limits system mail for each recipient, each recipient domain and each class (administrator, visitor, security notice) for each hour and day. A spent budget answers an administrator with `429 systemMail.budgetSpent` and a retry time. A visitor gets the normal answer and no mail. The panel shows the mail sent in the current hour.
- **Migration 197 (`system_mail`).** It adds the tables `system_mail_settings` and `system_mail_budget`. Rollback drops both and loses the sender, the proof and the counters.
- **System email API and export.** New: `GET` and `PUT /api/admin/system-mail`, `POST /api/admin/system-mail/test` and `POST /api/admin/system-mail/address-proof`. The settings export carries the sender in the administrator section. The SMTP password travels inside the sealed bundle only. The server address is never exported. An import sets the sender as untested and never sets the server address.
- **Mail language.** Mail to a person without an account uses the source language, British English. Mail to an account owner uses the language of that account. Each language pack has a new file, `system-mail.json`, in its `backend` folder.
- **Invitation codes.** An administrator creates a code for one person, valid for 1, 7 or 30 days (30 by default). The panel shows the code, a QR code and a link once. It lists open, used, expired, revoked and closed codes with the user who used each. An open code can be revoked. The person opens the link or types the code on the invitation page, and then chooses a username, a password and an email address.
- **Email invitations.** An administrator enters an email address, and the server mails the link through the system sender. The invited address becomes the contact email of the new account and cannot be changed. The list shows the delivery state and a "Send again" button. Sending again gives a new code, so the old link stops working, and the expiry does not move.
- **Invitation refusals.** A spent mail budget gives `429 systemMail.budgetSpent` and leaves no invitation. An address that has an account gives `409 registration.emailInUse`.
- **Wrong invitation entries.** A wrong, expired, used or revoked code always gets the same answer (`404 invitation.invalid`). A wrong code counts against the address of the sender and against the failure budget of the entry point. A valid code never does. After ten rejected inputs under one valid code, the server closes that code, and the list shows it as closed. There is no time lock.
- **Invitation API.** New: `POST /api/admin/invitations`, `GET /api/admin/invitations`, `POST /api/admin/invitations/{id}/revoke`, `POST /api/admin/invitations/{id}/resend`, `POST /api/public/invitations/lookup` and `POST /api/public/invitations/accept`. The old route `POST /api/auth/accept-invitation` is removed. The creator of an invitation is stored as a user id. Settings export lists the open invitations by the hash of their code, and an import adds only hashes that the destination does not hold.
- **Migration 198 (`invitation_lifecycle`).** It adds the invitation kind, lifetime, revocation and delivery state. It also adds the account that used a code, the attempt counter, the closing mark and two audit columns. The email and creator columns may be empty now. Rollback deletes the code invitations and drops the new columns.
- **Self sign-up.** With the switch on, a visitor opens `/sign-up`. The sign-in page has no link to it. With a working sender, the visitor enters an address and gets the same answer for every address. A mailed link (`/sign-up/confirm`, valid for 24 hours, at most three sends) opens the form for the username and the password. If the address already has an account, its owner gets an "address in use" email and nothing else.
- **Sign-up without a sender.** The visitor enters the address, the username and the password in one form. The server cannot check the address, so the account always waits for approval.
- **Approval.** With "self sign-ups need approval" on, or without a working sender, a new account waits. Administration lists it as "Waiting for approval", and the overview shows how many wait. "Approve" lets the person sign in. "Reject" deletes the account and keeps only a digest of the username in the audit. The phone app lists waiting accounts and offers "Approve" too.
- **Usernames.** Every username that a person chooses, by sign-up or by invitation, is 3 to 32 characters. The server refuses reserved names, such as `admin`, `root` and `postmaster`, and every name that starts with `demo`. A taken username is refused with that reason. Accounts that an administrator creates keep the earlier rules.
- **Wrong sign-up entries.** A wrong or used link gets one answer (`400 account.tokenInvalid`). Ten rejected inputs under one link close it. A valid link never counts against any limit. Requests are answered at once, and the lookup, the link and the email follow in a work queue of 256 items. At most 500 sign-up requests are open at one time.
- **Account states.** A new column `local_users.account_hold` marks waiting accounts together with the status `suspended`, so a previous release refuses them. The server clears the hold of an account that a previous release activated. Only the owner can switch on an account that the owner switched off.
- **Sign-up API.** New: `GET /api/public/registration`, `POST /api/public/sign-up/request`, `/resend`, `/complete` and `/direct`. `GET /api/admin/users` adds `accountState` and `accountHold`. The companion users view adds `accountState`, and `status` keeps its two values.
- **Migration 199 (`account_holds_signup_tokens`).** It adds the hold column and the tables `signup_requests` and `account_tokens`. Rollback drops them and loses open sign-up requests and the holds. A waiting account then reads as suspended.
- **Proof of work.** Sign-up requests, resends and the sign-up without a sender need a small work proof from the browser. It uses SHA-256 in a Web Worker and takes about three seconds on an entry-level phone. The server issues a signed challenge at `GET /api/public/proof-of-work?entry=<id>`, which works once for 5 minutes. A bad proof gets `400 pow.invalid`, and the page fetches a new challenge once by itself. The signing key lives in memory, so a restart ends open challenges.
- **Server caps.** The entry points that send system mail, and the sign-up without a sender, have one cap for the whole server. The caps are 60 requests a minute for sign-up requests, and 30 each for resends and for the sign-up without a sender. A spent cap gives `429 request.rateLimited`. A request without a valid proof never spends it.
- **Mail per address.** One mail address gets at most 3 sign-up mails an hour, whoever asks. An address over that gets the same answer and no mail.
- **Sign-in limits.** A new client address charges the peer bucket (120 a minute) once. A known address charges none, and a locked identifier never reaches it (`429 request.rateLimited`). Three password hashes may run at once for sign-ins (`503 request.busy` after a 3 second wait). An identifier without an account now takes as long as a wrong password. A lockout writes at most one audit row (`login_locked`, keyed digest only) for each identifier in 15 minutes.
- **Client address and proxies.** The new limits use the client address that `AWESONIX_MAIL_TRUSTED_PROXIES` finds. Set it to your reverse proxy only, or to `none` when no proxy is in front. Do not keep the default when people reach the container through Docker port mapping without a proxy. Every visitor then comes from the Docker gateway, which the default trusts.
- **Wrong proxy setting.** Visitors then share one address entry, and a visitor can forge `X-Forwarded-For` to make new visitors wait. A valid link or code is never refused for this reason.
- **Alerts.** Administrators get at most one `registration-alert` notification for each entry point and hour, with the counts of failures, dropped work and lockouts. Every change of the system sender state (working, failing, lost) also writes one alert and clears the cached registration policy. New notification kinds: `registration-alert`, `recovery-reset-pending`, `account-reactivated` and `deletion-cancelled`. The taxonomy version stays 1, and installed phone apps accept the new kinds.
- **Web shell.** Every page of the web shell sends `Content-Security-Policy: frame-ancestors 'none'` and `X-Frame-Options: DENY`. The pages that read a secret from the link (`/sign-up/confirm`, `/reset-password`, `/cancel-reset`, `/invitation`, `/admin/system-mail/confirm`) also send `Referrer-Policy: no-referrer` and `Cache-Control: no-store`.
- **Migration 200 (`entry_limits`).** It adds the table `entry_target_counters`, with one-hour counters in 4,096 slots for each entry point and no address text. Rollback drops it and loses only the counters of the last hour.
- **Terms of use and privacy.** The sign-up page, the sign-up without a sender and the invitation page show both texts with a required tick box. The request step of the sign-up shows a short note only. The server ships default texts in British English. They are templates, and no lawyer has reviewed them. Each starts with a notice to review or replace it.
- **Terms check.** A visitor sends the ids of the two texts that the page showed (`acceptTerms`). A missing or old id gives `400 registration.termsRequired`, and the page loads the new texts.
- **Accepted versions.** Every new account stores the ids of the accepted texts, the time and the way of sign-up (`sign-up` or `invitation`). The server writes them in the transaction that creates the account. Accounts that exist before this version have no record. The server never changes or deletes a text while an account refers to it.
- **Replace and reset.** Administration has a Terms of use and privacy panel with a text box for each text. A save adds a new version, and the earlier versions stay. "Use the default text" adds the shipped text again as a new version. Saving the same text twice adds nothing.
- **Text rules.** A text is plain text of up to 100,000 characters. It has no control characters other than line breaks and tabs. The page shows it as text, so a tag is shown as typed.
- **Default text updates.** At every start the server writes a default text when it is missing or when the shipped one is newer than the stored default. It never overwrites a text that an administrator wrote.
- **Terms API.** New: `GET /api/public/terms`, `GET /api/admin/terms`, `PUT /api/admin/terms/{kind}` (`terms` or `privacy`, body `{"text": ...}`) and `POST /api/admin/terms/{kind}/reset-default`. A refused text gives `400 terms.invalid`.
- **Terms export and import.** The administrator section of the export carries both texts. An import adds a text only when its digest differs. The bundle also carries the accepted versions of an account as digests, and the destination's own record always wins. An older release ignores the new fields.
- **Migration 201 (`terms`).** It adds the tables `terms_documents` and `account_terms_acceptance`. Rollback drops both and loses every administrator text and every record of an accepted version.
- **Forgot password.** The sign-in page has a link to `/forgot-password`. With a working sender, the visitor enters a username or an email address and always gets the same answer (`202`). If the account can be reset, a mail with a link follows. The link (`/reset-password`) works for 1 hour and once. It ends when the password, the email or the account state changes.
- **After a reset by link.** A new password ends all web sessions and keeps the second factor on. A box "Also sign out my paired phones and other devices" (on by default) also ends paired phones, push endpoints and DAV passwords. A password-changed notice goes to the contact email.
- **Reset with a recovery code.** An account with a second factor can use one recovery code, with the username or email address, instead of the link. This also works with no sender. The new password takes effect 24 hours after the notice mail is handed over. With no sender at all the 24 hours start at once, and a failing sender holds the clock.
- **Cancel a reset.** The notice carries a cancel link (`/cancel-reset`). The owner can also cancel in Settings > Account or on a paired phone.
- **Cancelled resets.** A password change, new recovery codes, a change of the second factor, an administrator password reset, a suspension or a deletion cancels a waiting reset. After the 24 hours, the server checks the account, the second factor and the password version again. A reset that became due while the server was stopped restarts with a new 24 hours and a new notice.
- **Wrong reset entries.** A wrong, used, expired or burned link or recovery code gets one answer (`400 account.tokenInvalid`, `400 account.recoveryRejected`, `404 account.tokenInvalid` for the cancel link). A wrong entry counts against the client address, the target and the failure budget. A valid link or code never does. Ten refused passwords under one link or code burn it.
- **Forgot-password API.** New: `POST /api/public/password/forgot`, `/reset`, `/reset-by-code` and `/reset-cancel`, `GET /api/account/recovery-reset` and `POST /api/account/recovery-reset/cancel`. The phone route is `POST /api/companion/v4/settings/account/recovery-reset/cancel` (grant `account.security.manage`). The phone security status adds `pendingRecoveryReset`.
- **Migration 202 (`password_recovery`).** It adds `local_users.password_version`, the table `pending_recovery_resets`, a foreign key from `account_tokens`, and `user_recovery_codes.failed_attempts` with an index on the code digest. Rollback drops them and loses waiting resets and the version.
- **Delete your account.** Settings > Account has a "Delete your account" card. It asks for the password, and for the authenticator or a recovery code when two-factor sign-in is on. Then every way into the account stops at once. This covers web sessions, paired phones, calendar and contact device passwords, shared note links, browser push, mail sync, mail rules and AI. The data stays for 7 days.
- **Who cannot delete.** The founding administrator and the last usable administrator cannot delete their own account (`403 account.founderCannotDelete`, `409 account.lastAdministrator`).
- **Reactivation.** Signing in to a deleted account passes the password and the second factor, and then shows a reactivation step. It starts no session. "Reactivate my account" confirms (`POST /api/public/account/reactivate`), and the owner then signs in as usual. After 7 days the answer is `409 account.purgeStarted`. A wrong, used or foreign ticket gets `400 account.tokenInvalid`.
- **After a reactivation.** A working sender mails an `account-reactivated` notice. Reactivation brings back no phone, device password or note link.
- **Suspension.** Suspending a user ends the web sessions, the paired phones, the device passwords and the note links at once. A later activation does not bring them back. Mail sync of a plainly suspended account keeps running.
- **Administrator guard.** One lock order keeps one usable administrator and protects the founder. This holds when two administrators suspend, demote or delete each other at the same time (`409 account.lastAdministrator`, `409 account.founderProtected`). An administrator cannot end a deletion. Only the owner can.
- **Own delete in Administration.** An administrator cannot delete their own account in Administration (`DELETE /api/admin/users/{id}` gives `409 account.deleteOwnInSettings`, and the phone route gives `companion.administrationProtected`). Own deletion goes only through Settings > Account, with the password, the second factor and the 7 days.
- **Phones.** A phone credential that was revoked because its account stopped keeps the reason (`account-suspended` or `account-deletion`). Its next request gets `401 companion.authorizationInvalid` with the reason, only after the secret of the credential matched. The phone app then shows a text for that reason, removes its local data, and stops. A 401 without a reason keeps the plain unpairing, and the previous phone app treats every 401 as unpaired.
- **Phone: security and Administration.** The security page of the phone app shows a pending reset by recovery code with its time and a cancel action. The Administration overview shows the registration switches, the sender state, the user maximum and the waiting accounts. The user list shows the account state beside active and suspended, and offers "Approve". No account-creation route exists for phones.
- **Migration 203 (`account_deletion`).** It adds `local_users.deletion_requested_at` and `companion_devices.revocation_reason`. Rollback drops both and loses the time of every pending delete request and the reasons of the phones. A pending deletion keeps its hold, so the previous release still refuses it. The 7 days start again at the next upgrade.
- **Purge after 7 days.** The server checks for due deletions 2 minutes after it starts, then every hour, and every 5 minutes while a purge is open. A pass takes at most 5 open purges, 5 new accounts and 10 minutes. After the 7 days, the purge removes every stored item of the account in steps. It removes the mailboxes, the database rows, and then the saved note attachments, contact photos, avatars and mail objects. An object that another account still uses stays.
- **Purge end and resume.** The purge ends only when no mailbox, no reclamation entry for its mail, no pending search change and no user row is left. It also checks that every note, photo and avatar object is gone from its store. A store that is not configured stops the purge with an error. A purge that stops resumes at the step that did not end, and a second run changes nothing.
- **Administrator delete.** Deleting a user in Administration, or in the phone app, suspends the account, ends every access, and starts the same purge at once. The answer is `{"status":"deleted","purge":"queued"}`, and the phone route adds `status` and `purge` to `{"deleted":true}`. The account shows as suspended until the purge ends, which takes a few minutes. A sign-in then gets the answer for an unknown account. This also fixes a failure when you deleted a user who had contacts.
- **Audit.** A purged account stays in the audit trail as a random purge id (`target_purge_id`, `actor_purge_id`). The user id and the subject digest are gone. A purge ends with the entry `account_purged`.
- **Last administrator.** The purge of an administrator waits while no other usable administrator exists. Its hold stays, nothing is deleted, and the purge tries again every 5 minutes. The server writes `purge_waiting` once. The alert that goes with it has no recipient, because no other usable administrator exists.
- **Migration 204 (`account_purge`).** It adds the tables `account_purges` and `account_purge_objects` and two audit columns. Rollback drops them and loses the purge records, the keys of a running purge and the purge ids in the audit trail. The orphan scans find the files of an account in the purging hold again.
- **Previous release.** A deleted account is stored as `suspended` with a hold. A previous release refuses it at sign-in, at the second factor and at every password check. If an older release activates such an account, the next start corrects the row. For a deletion, the start also writes an audit row and a `deletion-cancelled` notice.
- **Export.** The deletion request, the holds and the purge records are not in the settings export. The settings backup coverage names them as deliberate exclusions.
- **AI provider presets.** The AI configuration page, on the web and on both phones, offers presets for OpenAI, Anthropic Claude, Google Gemini, Mistral AI, Groq, OpenRouter and Ollama. A preset fills in the address with its version path and a default model. A person then only adds an API key, and a link opens the key page of the provider. AI stays per user, and a preset makes a normal connection.
- **Preset values.** The values were read from the documents of the providers on 2026-12-08. A provider can change an address or retire a model, and then you edit the connection. The Ollama preset uses `http://host.docker.internal:11434`, because the server calls Ollama from inside its container. The new-connection form on the web takes its default address and model for each provider kind from the matching preset.
- **Presets API and export.** New: `GET /api/ai/v1/presets` and `GET /api/companion/v4/settings/ai/presets` (device bearer). `POST` and `PUT /api/ai/v1/connections` take an optional `presetId`, and an id that is not in the catalogue gives `400`. It is a display hint and changes no behaviour. The settings export carries it for each connection. An older importer ignores it, and an import drops an id that this server does not know.
- **Migration 205 (`ai_connection_preset`).** It adds the nullable column `ai_connections.preset_id`. Rollback drops it and loses only the hints.
- **Language packs.** Every new text exists in every language pack, for the web, the phone and the mail that the server sends. The terms and privacy default texts are British English only.
- **Sign-up retention.** The hourly purge pass now also deletes expired sign-up requests and their tokens, even when no new sign-up request arrives. An unconfirmed address is stored for at most 24 hours plus one pass interval of 1 hour, so about 25 hours in the worst case. The sweep on a new request stays.
- **Own row in Users.** On Administration > Users, Delete and Suspend are disabled on your own row, with a hint that you delete your own account in Settings > Account. The server refuses an own suspend too (`409 account.suspendOwn`; the phone route already refused it). Demote on your own row stays; the last-administrator guard covers it. Two new web hint texts and one error text in every pack.
- **Rollback.** Migrations 196 to 205 have down steps. A previous release does not start on the newer schema, so restore the backup, or run the down steps. After the down steps, these accounts stay suspended: accounts that waited for approval, accounts that their owners deleted, and accounts in a purge. The previous release refuses them, and it refuses revoked, closed and expired invitations too.
- **Rollback limits.** The previous release accepts an open email invitation without your switches, the user maximum and the new username rules. Mail sync of an account with a pending deletion can run again, and nobody can read the results. The administrator guide has the full list.

## 0.116.3–0.116.4 — Mail first: a faster phone start · 2026-12-06 to 2026-12-07 (Development)

- **Start order (N).** The phone shows mail first. Notification state, push registration and endpoint cleanup start after the inbox (up to 3 seconds later, at most 10), not before it. A tap on a notification is never delayed.
- **Cheaper storage opens (V).** Each native storage boundary keeps an in-memory verification record, and a plain notification read no longer re-arms polling. This needs no migration. A key removed outside the app fails the open one step later, with the same result.
- **Gate, preview and key reuse.** Background work waits behind one gate for each paired scope. The preview stays until the full list replaces it, and one protected key lookup serves a foreground period. Contacts, Calendar and Tasks can be up to 3 seconds staler after a start.
- **Notifications over local plain http (F-2, F-3).** Before 1.0.0, reminder checks accept plain http to a local address on both phones (loopback, private and link-local ranges). The iPhone refused it on every read, and the Android poller refused it on every poll. A public plain-http address is still refused. Store builds with an https server are not affected.
- **iPhone unpair (F-4).** "Remove account from this device" no longer stops at "Storage recovery required" when the app has no calendar access. "Reset local cache" still leaves a paired mailbox scope on the phone; a later release changes that.
- **Measured on test phones (debug builds, local stack).** Android full inbox 5.9 s to 3.2 s, return refresh 3.6 s to 0.25 s; iPhone full inbox 0.50 s to 0.40 s. See `docs/development/companion-performance-observations.md`.
- **Upgrade.** No server step and no migration; the changes come with the next phone app build. Existing pairings stay.
- **Rollback.** Start the previous phone build. Do not reset the local cache while the outbox holds unsent changes.
- **Release tests (0.116.4).** The test inventory lists the phone pairing origin test again, so the smoke suite and the public release pass. No product change and no upgrade step.

## 0.116.0–0.116.2 — Phone and server compatibility · 2026-12-04 to 2026-12-05 (Development)

- Android and iOS report which side needs an update when discovery confirms a version mismatch. The message includes the required version when the server provides it.
- Companion discovery keeps the existing v4 contract and advertises the server release and compatibility minima. Missing optional features have a reason in the phone app.
- Existing device approvals and protected local data are preserved. No database migration or new pairing is required for compatible combinations.
- The pairing QR code never carries a loopback address such as `127.0.0.1` or `localhost`, which a phone cannot reach. If the browser runs on the server itself, enter the server's network address under "Server address for the phone". The web app remembers it.

## 0.115.10 — Paste images into the message body · 2026-12-04 (Development)

- The web composer saves pasted images with the draft and sends them inline. A recipient can see them with external image loading off.
- Android and iOS can preserve and send these drafts. Edit the image or its surrounding text in the web app.
- Upgrade requires no migration. Use the current server to reopen a draft with a pasted image before editing it. The earlier web editor does not preserve the image when it edits the draft.

## 0.115.5–0.115.9 — Remote images wait for a free server slot, and a failed image shows a box · 2026-11-19 to 2026-11-29 (Development)

- **Images in a long message.** The server loads each remote image of a mail for the reader and runs at most 8 loads at once. A request beyond the 8th was refused at once with HTTP 429, so a message with many images showed only some of them. A request now waits up to 5 seconds for a free slot, and then gets 429 as before. A request that the reader cancels while it waits leaves at once. The limits for addresses, size, redirects and fetch time do not change. The web reader and the phone app share this server limit.
- **Failed image.** An image that still cannot load shows a dashed box with a small icon and the description that the sender gave, in the web app and the phone app. A tiny image keeps its place and shows no box.
- **Upgrade.** No step and no migration. The phone app needs no new build for the wait; the box comes with the next phone app build.
- **Rollback.** Start the previous image. Messages then load as before, and a failed image shows its description as text.
- **Build tooling (0.115.7).** The tests of the Android release build now create their fake key header and fake passwords when they run, so the CI secret scan finds no literal in the source. No user-visible change and no upgrade step.
- **iPhone app on iOS 27 (0.115.9).** An iPhone app built with the iOS 27 development kit closed at once when it opened, because it did not use the scene lifecycle that iOS 27 requires. The app now uses it. No server step and no migration; the fix comes with the next iPhone app build.

## 0.115.1–0.115.4 — Standard image labels and a neutral offline archive name · 2026-11-17 to 2026-11-18 (Development)

- **Image labels.** The image now carries four standard labels and no others: `org.opencontainers.image.title`, `version`, `revision`, and the new `created`. The four custom labels of earlier versions are gone. They held the project name, the lab flag, the build number, and the clean or dirty state. The `created` label holds the build time in UTC, and the build number is the Unix form of that time. A script that read a custom label must read a standard label instead.
- **No build attestation.** The image is one plain manifest. Earlier images had a build attestation beside it. A tool that reads the attestation finds none.
- **Offline archive name.** The offline image archive now loads the image as `awesonix-mail:<version>`. Earlier archives held a local development name, and the retag line of the Docker, Synology, and Unraid guides used it. Use the line in the guide of the same release.
- **Upgrade.** No step and no migration. The running service does not change.
- **Rollback.** Start the previous image. It carries the earlier labels, with no `created` label.

## 0.114.5–0.115.0 — Every user has a default calendar · 2026-11-16 to 2026-11-17 (Development)

- **Default calendar.** A user with no calendar of their own now gets one named `Default`. A birthday, Google or ICS calendar does not count as one. The server creates it the first time the user's calendars are read, on the web or on the phone, and after a settings restore. The name is stored in English, and each app shows a label in the user's language while the name is unchanged. A user who has calendars but no default setting gets the setting moved to their first calendar; no new calendar is made. Meeting invitations keep creating their own calendar, named "Calendar" in the language of the receiving account.
- **Protection.** The calendar that the default setting names cannot be deleted or archived. The server answers HTTP 409 with the code `calendar.defaultProtected`, and both apps tell the user to choose another default first. A save or restore with an empty default keeps the stored one.
- **Upgrade.** No step and no migration. The first read creates the missing calendar, and a phone receives it with its next sync. Each creation writes one log line, `calendar-default: ensured case=created|repaired user=<id>`, without an address.

## 0.114.4 — Rule editor folder list stays in the window · 2026-11-16 (Development)

- **Rule editor folder list.** The "move to …" folder list of a rule took a fixed 68vh share of the window, so at about 900 px it opened over the top edge and hid the dialog title, and it drew behind the small rule panel. The list now caps its height at the space the menu has, keeps a collision padding, and draws above the panel. This fixes two reported problems of the folder list.
- **Two rows named "Promotions".** The two rows are two real folders, for example a provider container such as `[Gmail]/Promotions` beside a folder named `Promotions`. The folder list is correct; both rows render the same label.

## 0.114.1–0.114.3 — Same answer for a repeated phone request · 2026-11-15 (Development)

- **Repeated phone requests.** The first answer to a phone settings change, such as adding a mailbox, or to a mailbox connection probe carried the time with nanoseconds on Linux, while the Database keeps microseconds. A repeated request got the stored time, so the two answers differed in the last digits. The time is now cut to microseconds before it is used, so the first answer and a repeated one are identical. No Database change and no upgrade step.

## 0.114.0 — Database set-up in the first-run wizard, with live progress · 2026-11-14 (Development)

- **The wizard asks for the database first.** The set-up wizard has six steps now, and the database is step 1 of 6. The environment variables still win: when the database host and password are set, the wizard does not ask.
- **Fast start and live progress.** The container starts answering within seconds. A status page shows the state, and the health state is `starting` from the first second until the build ends. The build of the database runs in the background while the owner answers the other steps. Progress shows in the page and in the container log.
- **Optional variables.** `AWESONIX_MAIL_DATABASE_HOST`, `_PORT`, `_NAME`, `_USER`, and `_PASSWORD` are optional in the Docker, Synology, TrueNAS, and Unraid templates. An empty value counts as not set. Host and password decide: both empty means the wizard collects the settings. Name and user alone never count as set. A distribution compose file with no database values reaches the wizard.
- **Partial settings.** A set host and password with an empty name or user stops the start and names the missing variable. The Unraid descriptions of port, name, and user say to keep the default.
- **Limits.** The Synology file no longer sets `cpus` and `pids_limit`. The Docker and TrueNAS files show them as commented examples. The Unraid template keeps its limits in ExtraParams.
- **Stop grace period.** The stop grace period is 120 seconds in all templates and in the development compose file, so that a migration step can finish. The Unraid template adds `--stop-timeout=120` to ExtraParams.
- **Health check.** The start period of the image health check is 60 minutes. A person who does not enter the settings sees `starting` for 60 minutes, then `unhealthy`. Docker does not restart the container for that, but a tool that restarts unhealthy containers would.
- **New file `database.json`.** The wizard saves the settings in `database.json` in the secrets folder, next to `master.key`. It is plain text with the mode 0600 and holds the password. Include it in backups.
- **Recovery unlock code.** If the saved settings do not work, the container log prints a one-time unlock code, and the browser can unlock the database step. The code has 8 characters, is valid for 15 minutes, works once, and is void after 5 wrong tries. After an unlock, `database.json.old` holds the old password. Delete it.
- **Languages.** The 14 language packs get 142 new texts each. Agents wrote them, and no native speaker has reviewed them. The existing text `shell.setup.database.managed` now reads `Database · connected`.
- This update adds no database migration.
- **Upgrade.** Update the image and the template. The five database variables may stay as they are, or may be empty. Check the stop grace period of your own compose files.
- **Rollback.** Start the previous image. It reads the same environment variables and the same schema, and it ignores `database.json`. An install that the wizard configured needs the five variables set by hand.
- **Risks.** The password travels over plain HTTP on the local network before 1.0. The database step is open to the first visitor, like the administrator step. A LAN client can burn the unlock code.
- **Risks of the checks.** MariaDB 11.4 does not check the REFERENCES privilege. A dirty schema after a hard kill still needs a documented manual fix. The wizard is tested with MariaDB 11.4.
- **Risk of the build.** A stop or restart of the database server while a build step runs leaves the schema dirty, and the build does not resume. It needs the manual repair in the troubleshooting guide. A server that is only not reachable between steps does not cause this.
- **Not run.** The health state and the start on Synology and Unraid. Real screen readers. A native review of the 142 new texts in the 14 language packs.

## 0.113.0 — British English as the source language, and language selectors for many languages · 2026-11-14 (Development)

- A new pack `en-GB` is named "English" and uses British spelling and words, such as Bin, Auto-bin, Organiser, Colour, and Postcode. It becomes the source and default language. `en-US` stays and is named "English (United States)". It is now a variant of the source (`"variantOf": "en-GB"` in its `info.json`).
- **Existing accounts.** An explicit `en-US` choice stays `en-US`, in the database, in web storage, and on the phone. The migration 000195 rows are not changed, and this update adds no migration. An Automatic account follows the browser or phone language: `en-US` stays `en-US`, `en-GB` is `en-GB`, and a bare `en` or an `en-AU`, `en-CA`, or `en-IN` tag now gives `en-GB`. A stored bare `en` in an old backup follows the same rule.
- **Server texts follow the source.** Some server texts follow the source for an Automatic account. They are the AI answer language "app", briefings, meeting texts, the public note share page, and fallback texts. They change from American to British spelling. The language name that the AI receives for the source is now "English".
- **Language menus.** A language name shows its region when two packs share a language, for example "Englisch (Vereinigtes Königreich)" and "Englisch (Vereinigte Staaten)". Own names are not affected.
- **Language selectors.** Interface language, My language, and the AI answer language use a searchable list on the web and a full-screen picker on the phone. The search matches the own name, the English name, and the code, ignoring case and accents. A name that starts with the typed text ranks first. The components read the language list from the registry, so a new pack folder appears in every selector.
- **Filter languages.** The three presets stay. Custom pick shows the chosen languages as chips with a count. A menu on the web, or a picker on the phone, adds search, Select all, and "Done (N selected)". At most 24 languages can be chosen, and at least one must stay chosen.
- **No contract change.** The requests, the stored values, and the settings backups are the same as before. Filter settings save in order: the first change goes out at once, and the latest list follows. All packs have 11 new messages (`languagePicker.*`); no native speaker reviewed the translations.
- The keyword lists hold both spellings of "licence". The filter-group word limits are unchanged.
- The Android channel name is now "Synchronisation". The iOS permission prompts say "synchronises". The phone needs a new build to follow the default language.
- **Rollback.** Start the previous image. A stored `en-GB` reads as Automatic in an older build, and a settings backup with `en-GB` drops the language with a warning. No data is lost, and no migration needs an undo step.
- **Risks.** With `en-GB` as the interface language, the 24-hour time of the date formats "locale" and "iso" shows no leading zero (4:00, not 04:00). This is what the browser gives for `en-GB`, and the `eu` format already did so. The command-palette keywords keep the old words as well. Some Go diagnostics (error and log texts) keep American words; the list is in the plan folder.
- **Not run.** Real screen readers, soft keyboards, and the Android back gesture on a device were not tested. The Java unit tests of the Android texts and the Xcode project were not run here.

## 0.112.0 — Eight more languages · 2026-11-13 (Development)

- Eight language packs ship with regional codes: Japanese (`ja-JP`), Korean (`ko-KR`), Chinese Simplified (`zh-CN`), Russian (`ru-RU`), Ukrainian (`uk-UA`), Polish (`pl-PL`), Spanish (`es-ES`), and Italian (`it-IT`).
- Before this update the eight were candidates with `"shipping": false`. The owner decided on 2026-11-13 to ship all of them.
- Each language ships in the web app and the phone app. It also ships the Help, the texts from the server, the keyword lists for filter groups, and the iOS permission texts. The iOS texts sit in one `.lproj` folder per language code. The language menus list the new languages in their own names.
- This update adds no database migration. The upgrade order is unchanged: upgrade the server first, then the phone app. Existing accounts keep their languages and their Filter languages lists.
- **Risks.** No native speaker has reviewed any of the eight packs. Agents wrote and reviewed them. The keyword lists are drafts, and mail can land in the wrong group.
- **Not run.** Nobody ran device smoke tests for CJK fonts, line breaking, long Russian, Ukrainian, and Polish labels, or the regional `.lproj` folders on iOS. Nobody checked the Gmail and Apple Mail phrases of the glossaries against the live products. The file `docs/development/localization-candidates.md` lists all doubts.
- Not changed: the number words, the duration units, and the relative-date words still sit in the server code for the five first languages only. The new languages do not get them.
- **Rollback.** Start the previous image, and restore the backup when you want to remove data written after the upgrade. No migration needs an undo step.
  - Going back past 0.111.0: read the guard of migration 000195 in the operations guide.
  - Going back past 0.112.0: check rules with long word lists first (see the caveat below).
- **Keyword lists hold more words.** A has-any filter condition now holds at most 400 words and 8,192 bytes. The earlier limit was 200 words and 4,096 bytes (owner decision of 2026-11-13). With 13 shipping languages, the full expansion of one keyword group held more than 200 words. The largest groups are promotions (237), security (210), service (192), bookings (191), and billing (175). Rule-group conversion and reversal failed for accounts in the filter mode "All languages".
- The web request body limit for a filter rule is now 256 KiB, up from 128 KiB. The limit is `groups * terms * 8,192 + 64 KiB`. The phone reads the new limits from the web contract. The frozen phone copies of contract version 2.1 keep 200 words and 4,096 bytes on purpose.
- **No migration for the new limit.** Rules live in `local_mail_filter_rules.condition_json`, a LONGTEXT column with a JSON_VALID check.
- **Rollback caveat for long lists.** Check rules with long lists before you roll back.
  - The down guard of migrations 000193 and 000194 counts only rules at condition schema 4 or higher. It does not block a plain list of 201 to 400 words.
  - A build older than 0.112.0 refuses to save such a rule, and the phone app drops it. The older incoming path still matches subject lists.
  - The command `rules-groups reverse` writes up to 400 words. Its promise that an older build can read the rules holds only up to 200 words.
  - The phone sends a rule in one command of at most 60 KiB. A rule above that size shows "too large, edit on the web", from about eight full lists.
- **Rule sentences use the marks of the language.** The pack file `client/rule-sentence.json` has four optional fields: `wordSeparator`, `listSeparator`, `clauseSeparator`, and `sentenceEnd`. The defaults are the old ASCII marks. ja-JP and zh-CN set no word space, the list mark `、`, the clause mark `、` (ja-JP) or `，` (zh-CN), and the end mark `。`. ko-KR keeps the defaults. The Japanese result needs a native look.
- Not changed: the briefing assembler still ends its lines with an ASCII period. This stays open.
- **Pack text fixes.** The ko-KR phone text `mail.flaggedOnly` now matches the web folder name. In the eight packs, 26 phone texts `contacts.import.*` now equal the web texts, because the parity tests require it.
- The default text of the Android app is untouched.
- The offline-catalog check of the phone app now verifies every script. A missing or lazy catalog of a new language fails the build.

## 0.111.0 — Regional language codes · 2026-11-13 (Development)

- **Before upgrading, back up the database.** The update adds migration 000195. It rewrites the stored short codes `en`, `hu`, `de`, `nl`, and `fr` to `en-US`, `hu-HU`, `de-DE`, `nl-NL`, and `fr-FR`. It does so in five places: the interface language, My language, the AI answer language, the meeting review language, and the Filter languages lists. It also removes the default value of the column `review_locale`. No stored choice resets to Automatic.
- **Upgrade the server first, then the phone app.** An older phone app keeps sending the short codes. The server resolves each short code and stores the regional code. An older settings backup restores its languages in the same way. A settings export from this version holds regional codes. An older server drops them with a warning, so import such an export only into this version or later.
- **Rollback.** The migration has a down step that moves the five regional codes back to the short codes. A guard refuses the down step while a stored value, such as a later added language, has no short form. Change those values first. The default rollback is a restore of the backup. The operations guide has the steps.
- Every language pack folder is now named `<language>-<REGION>`. The five first packs are `en-US`, `hu-HU`, `de-DE`, `nl-NL`, and `fr-FR`. The validator refuses any other name. It also requires exactly one source pack, which is the fallback language. The code reads the source language from the packs, so the code names no language.
- A language tag that names a region now finds its pack. A tag that equals a pack code matches without regard to case. Otherwise the tag matches the one pack with the same language and script. A tag with two candidates, or with another script, falls back to the source language. The server, the web app, and the phone app give the same answer.
- A stored regional choice is never changed to another code. A stored short code, such as `hu`, resolves to its regional pack, and migration 000195 rewrites the stored short codes.
- The language menus show each language in its own name. The English entry now reads "English (United States)". The menus no longer ask the browser for the own name of a language.
- Not changed: the number words, the duration units, and the relative-date words of the five first languages still sit in the server code. A new language does not get them from its pack.

## 0.110.2–0.110.4 — Dependency security updates · 2026-11-13 (Development)

- This update raises dependency versions to clear the advisories of the third-party check (issue #31). It adds no feature and changes no setting. It adds no migration, and it needs no database backup beyond your usual one.
- Install the new phone app (0.110.2) with the server update. It carries Capacitor 8.6.2, which fixes the critical advisory GHSA-rvm3-566m-v7fv in the Android and iOS shells.
- Server: Go 1.27.4 builds the image (module level `go 1.27.0`, `toolchain go1.27.4`). The Go modules `x/crypto` 0.59.0, `x/net` 0.62.0, `x/text` 0.44.0, `grpc` 1.85.0 and `golang-jwt/jwt` 5.3.1 moved, with the modules that they require. A source build on Windows with Go 1.26 downloads Go 1.27.4 on first use.
- Web app: the editor packages (Tiptap with ProseMirror) moved. The web app main file grows by about 406 KB; the page code is the same.
- The checks of this version covered logins, the settings backup, note import, a mail send between two test accounts, and the compose editor. Web push and Google Calendar had no live account on the test stack. Only the unit tests cover them.

## 0.110.0–0.110.1 — Language packs and filter languages · 2026-11-13 (Development)

- **Before upgrading, back up the database.** The update adds three migrations (000192 to 000194). The first accepts any well-formed language tag as the interface language. The other two add a table for My language and a table for Filter settings. Each migration has a down step that names what it loses. A down step is refused while a rule holds a keyword group.
- Install the new phone app (0.110.0) with the server update. An older phone app does not know the new settings or keyword groups. Install the new app before you create a rule with a keyword group.
- My language is new. It is your mother tongue. You set it next to Interface language in General, Language & region, on the web and on the phone. It does not change the language of the app. Existing accounts start with it empty.
- Filter languages are new. They have their own Filter settings page in the Mail menu, after Rules, on the web and on the phone. Choose "My language + English", "All languages", or "Custom pick". Existing accounts keep all five languages that exist today: English, Hungarian, German, Dutch, and French.
- A rule condition can use a keyword group, such as Invoice and payment words. The rule shows the group by name. It matches only the words of your filter languages. The word panel shows these words for each language. Words that you type yourself match in any language. Suggested rules and rule offers count only the words of your filter languages.
- Existing rules keep matching as before. Administrators can convert old rules to keyword groups with the command `awesonix-mail rules-groups convert`. It shows a dry run and changes nothing until you add `--apply --yes --owner`. It converts a rule only after it proves that the rule matches the same words. The command `rules-groups reverse` writes the words back.
- My language and Filter languages are part of the settings export, and the import restores them. The import drops an unknown language code and warns about it. An older server refuses an export from 0.110.0.
- The interface-language menus show each language in its own name, on the web and on the phone. The menus are sorted alphabetically, with Automatic first. The AI answer-language menu shows the names in the app language. The order of these menus changes. The old order (English, Hungarian, German, Dutch, French) no longer applies.
- Help is translated into Hungarian, German, Dutch, and French. What's new stays in English.
- Under the hood: you add a language with one folder and one command, with no code edits. The checks fail if a generated file is out of date.

## 0.109.0 — Full translations · 2026-11-11 (Development)

- **Before upgrading, back up the database.** The update adds one column to the assistant history table (migration 000191). It changes no existing data. Install the new phone app to get the translated phone texts.
- The app speaks Hungarian, German, French, and Dutch in full. Every text of the web app and the phone app was checked again and retranslated where needed. The product owner reviewed the Hungarian texts. Independent reviews checked German, French, and Dutch. No native speaker has reviewed them yet.
- Texts from the server appear in your interface language. This covers assistant action cards (summaries, titles, undo texts, and failures), assistant errors, and settings import warnings. It also covers the suggested name of a rule and notification texts. Older assistant history keeps its English text.
- Phone notifications show their titles, texts, and Android channel names in your language. Web notifications do the same for the generic texts.
- Weekday and month names follow the interface language. The date format setting changes only the order and the numbers. The 12-hour marker follows the interface language too. File sizes on the phone use the decimal mark of your language.
- The public note share page follows the browser language of the reader. It supports Hungarian, German, French, and Dutch, and shows English otherwise.
- Stock folders of your mail provider show a translated label. These are Inbox, Sent, Drafts, Bin, Spam, Archive, All Mail, Starred, Important, Chats, Promotions, Updates, Social, and Forums. The server names do not change. Custom folders keep their names.
- Replies and forwards use "Re:" and "Fwd:" in every language. Local prefixes on incoming mail, such as "AW:" or "WG:", do not stack. The phone writes the "wrote:" line of a reply in your language. It does the same for the forwarded header.
- Rules read as natural sentences in German, Dutch, Hungarian, and French.
- The iOS permission prompts are in Hungarian, German, French, and Dutch.
- The English texts are consistent. "Message" names the object, "Spam" replaces "Junk", and the button is "New message". "Sync" names every sync action. Briefings are "Daily briefing" and "Mail activity briefing". Counts use correct plurals, such as "1 draft" and "2 drafts".
- Mailboxes show "Paused", and user accounts show "Suspended".
- The phone loads its mail settings again for accounts that have a local folder.

## 0.108.0 — Faster, reliable briefings · 2026-11-10 (Development)

- **Before upgrading, back up the database.** This update deletes the data of the old briefing method. Published briefings stay readable.
- Briefings read whole mails in one or a few AI calls. A weekly briefing now takes seconds instead of many minutes. Mail that arrives during a briefing no longer stops it.
- Each AI connection has Context window and Answer limit settings, below Timeout. Leave them empty to use the size that the server reports, or 131,072 tokens.
- A mail that the AI cannot summarise appears as a sender-and-subject line with its reason, and the briefing shows as partial. A briefing fails only when the AI provider is unavailable or too many mails fail.
- A mail stored in two folders counts once.
- Briefings and Insights write all text, including actions, in the configured answer language. Names, references and amounts stay as written in the mail.
- Insights show a short summary and an Action needed list. Account notices with a required step and a date offer a task with that deadline.
- An older briefing whose items are all actions loads its last page again.
- The Vigil counter uses the same style as the notification counter. The phone app's AI connection editor also has Context window and Answer limit.

## 0.107.0–0.107.3 — Complete briefings and Mail workflows · 2026-11-09 (Development)

- Setup validates the administrator user name before advancing; email addresses remain in their separate field.
- Briefings wait for complete periods and required analysis. Clear sections keep Updates and Promotions concise and retain explicit actions, events and birthdays.
- Selection presets affect the current page. Settings keeps Support Awesonix visible; the Awesonix command-palette sequences are g c and j p.
- Create rules from an exact message on web or phone, with editable conditions, separate apply confirmation and retained recovery state.
- My Day provides Calendar and Tasks beside Mail, or below New mail on compact screens, preserving Mail and compose work.
- Dependency maintenance reports remain informational, including critical findings and Unknown coverage. No dependency update or schedule is enabled.
- A TrueNAS Custom App template is prepared; actual platform qualification remains pending.

## 0.104.0–0.105.0 — Meeting guests · 2026-11-06 to 2026-11-07 (Development)

- **Before upgrading, back up the database and update phone apps with the server.** Schema rollback is refused once meetings exist.
- Invite up to 200 guests to your calendar events. Invitations, updates and cancellations send only after confirmation; delivery failures appear beside each guest.
- Control guest invitations and guest-list visibility. Guests on this server invited at their account email can edit when permitted. Editing defaults to off; inviting others and seeing guests default to on. Guests cannot change permissions or cancel for everyone.
- Receive invitations and automatic updates in your calendar, and answer Yes, Maybe or No from mail, Calendar or your phone. Offline answers wait for connection; unavailable sending saves the answer with a notice. Time or recurrence changes reset answers.
- Junk invitations wait until moved out. Signed invitations reject unsigned updates; forwarded guests need permission and a DKIM-signed answer. Response notes remain inside Awesonix Mail.
- Cancelled meetings remain visible until removed. Newer invitations or updates restore removed meetings. Choose whether response emails stay in Inbox or move to Archive.
- Meeting mail does not stay in Sent: provider copies from the first seven days move to Bin, without permanent deletion. Mirror-only mailboxes stay unchanged. DAV apps display meetings; edit guests, time zones and repetition in Awesonix Mail. Settings backups preserve meeting details; restoring sends no mail.

## 0.103.4–0.103.5 — Briefings · 2026-11-03 (Development)

- Briefings arrive at their configured time and retain usable results after partial failures. Weekly and monthly briefings identify their limit of the newest 1,000 analysed messages.
- Ready briefings send an Assistant notification by default; disable it in notification settings.

## 0.103.3 — 2026-11-02 (Development)

- Failed read, star and move changes on the phone settle to server state after three attempts. Unsent mail, edited drafts and destructive operations preserve local content; Mail activity explains failures.

## 0.103.0–0.103.2 — Folder spacing and interface scale · 2026-11-02 (Development)

- Choose Condensed, Normal or Relaxed folder spacing across devices. Phone message lists keep dates visible beside shortened subjects.

## 0.101.6–0.102.0 — Keyboard shortcuts · 2026-11-01 to 2026-11-02 (Development)

- Choose the Awesonix Left-handed shortcut profile. Standard shortcuts add Search, shortcut help, Administration, Delete/Bin and selection-wide read/unread actions, respecting editors and permissions.

## 0.101.3–0.101.5 — Phone mail refresh · 2026-11-01 (Development)

- Phone refresh recovers from stalls and reconnection, preserving saved mail and pending actions. Errors identify connection, access or storage problems.
- Affected phones recover after the server update without an app update.

## 0.101.0–0.101.1 — Filter offers without AI · 2026-10-31 to 2026-11-01 (Development)

- Newsletter filter offers work without AI. Exclude senders or offer again from Rules; backups preserve exclusions, and older imports add their exclusions.
- Folder creation reuses matching folders, retains edits after failures and explains restrictions on read-only mailboxes.

## 0.100.0 — 2026-10-31 (Development)

- Switch interactive mailboxes back to mirror-only. Started provider changes finish; pending changes wait until interactive access returns, without duplicate sends.
- Imported rules retain their enabled state and wait for missing folders. Later edits replace the wait; export names rules with missing folders.

## 0.99.2–0.99.3 — Selecting and marking mail · 2026-10-30 to 2026-10-31 (Development)

- Select the current mail page with one checkbox. Read/unread actions affect the whole selection, including mixed selections.

## 0.99.0–0.99.1 — Smarter Auto-bin rules · 2026-10-30 (Development)

- Rules support sender patterns, multilingual expiry dates and delivery-aware parcel cleanup. Starred mail receives no rule deadline; long-lived mail stays unless explicitly included.
- Filter offers suggest conditions and explain retention decisions. Backups preserve rule conditions and deadlines; incompatible older versions refuse the backup.

## 0.98.3 — 2026-10-30 (Development)

- Rule previews and tall dialogs fit the screen, and duration choices remain accessible.

## 0.98.1–0.98.2 — Readable accent colours · 2026-10-30 (Development)

- Accent colours, focus indicators and unread counts stay readable across themes on web and phone.

## 0.98.0 — 2026-10-30 (Development)

- Build, test, duplicate and reorder rules as editable sentences on web and phone, with match explanations and history. Auto-bin supports one year.
- Matching rules act in order until Stop; later rules can apply other actions after mail is placed. Word lists support whole words, prefixes and phrases.

## 0.94.0–0.97.0 — Mail insights and suggestions · 2026-10-28 to 2026-10-29 (Development)

- Mail highlights suggested tasks, events and contact updates for review. Saving links the item and stops repeat suggestions; existing contact values stay unchanged.
- Newsletters offer filters with conditions and matching-mail previews. Analysis remains opt-in or on request; local models may take about ten seconds longer.

## 0.93.0 — 2026-10-28 (Development)

- Phone notifications open fully saved messages, including trusted images. Failed notification checks retry; deleted messages are excluded.
- Mailboxes open faster, allow early mail actions and support pull-to-refresh with visible progress.

## 0.92.2 — 2026-10-27 (Development)

- Write signatures once; sent mail includes plain-text and HTML forms. Web offers rich-text editing; phones edit plain signatures and display formatted signatures read-only.

## 0.92.0–0.92.1 — Contact names · 2026-10-26 (Development)

- Choose eight contact-name formats or a custom display name. Display, sorting and backups preserve the choice across web and phone.

## 0.90.3–0.91.6 — Themes, palettes and accents · 2026-10-25 (Development)

- Choose Original or Neutral palettes across devices, with clearer text, unread dates and accent controls. HTML mail retains its original light presentation in dark mode.

## 0.90.1–0.90.2 — Portable account settings · 2026-10-25 (Development)

- Settings export supports Android contact mirrors. Importing founder settings into regular accounts preserves their role, mailbox limit and installation policies.

## 0.90.0 — 2026-10-24 (Development)

- Choose three font styles with previews. Your choice follows your account, phone and settings backups.

## 0.85.0–0.89.2 — Notes, sharing and phone support · 2026-10-21 to 2026-10-23 (Development)

- Create formatted notes with images, checklists, tags and reminders on web and phone, including offline edits. Import, export or save mail as notes; conflicts preserve copies.
- Share pages with viewers or editors, or publish expiring, revocable links. Shared additions use the owner's storage; private notes cannot be shared.
- Private notes encrypt text and images with a four-to-eight-digit PIN, automatic locking and optional phone biometrics. Repeated failures slow unlocking; sensitive privacy changes require password and second-factor checks.
- Backups include private notes, but exclude sharing, public links and PINs. Restored private notes remain locked until you set a PIN.
- Administrators can set storage limits and trusted proxies for correct login limits and audit addresses. Phone reminders support local HTTP servers.

## 0.84.0 — 2026-10-21 (Development)

- Open event locations in your chosen web map service or an installed phone map app.

## 0.83.0 — 2026-10-19 (Development)

- Server administrators can use `recover-founder` to recover the founder account. Recovery shows a temporary password once, signs out sessions and optionally removes the authenticator.
- Docker and Synology disable remote diagnostics by default. To enable it, set `AWESONIX_MAIL_DEBUG_LOG_ADDRESS` to `0.0.0.0:8182` and publish the port. Unraid is unchanged. Rule history distinguishes applied, blocked and failed actions.

## 0.82.1–0.82.2 — Installation guides and help · 2026-10-14 (Development)

- Illustrated guides cover installation, database setup, sign-in, browser-first phone pairing, HTTPS, backups and recovery for Docker, Unraid and Synology.

## 0.82.0 — 2026-10-14 (Development)

- Phone navigation includes mailbox folder trees, calendars, task boards, address books and contact labels. Calendar visibility follows your account; due tasks appear in Calendar.

## 0.81.6–0.81.8 — Rich mail on phones · 2026-10-14 (Development)

- Phone mail preserves rich formatting and fits wide messages to the screen. Previously saved messages refresh when opened online.
- Allowed remote images load through your server to protect your device address, limited to normal image formats and 10 MB.

## 0.81.5 — 2026-10-13 (Development)

- Phone fields, lists, checkboxes and grouped settings follow the app's theme, fonts and sizes.

## 0.81.3–0.81.4 — Opening and closing Vigil · 2026-10-13 (Development)

- Closing Vigil restores the previous phone screen. On web, it restores the agenda if it was open before.

## 0.81.2 — 2026-10-13 (Development)

- Downloaded releases include user, administrator, installation, operations and troubleshooting manuals.

## 0.81.0–0.81.1 — Vigil on the phone · 2026-10-13 (Development)

- Phone Vigil shares browser conversations, uses the open item as context and shows mail insights. Prepare, apply and undo changes within your approved access.

## 0.80.1 — 2026-10-13 (Development)

- Search ignores accents, matches word beginnings and covers every folder from Unified inbox. The search index rebuilds once after updating.
- Search reflects changes from other mail clients; missing message content downloads again when opened.

## 0.80.0 — 2026-10-13 (Development)

- Phone synchronisation reduces storage activity and transfers changed calendar and task items. Phones offline over 30 days refresh their mail list.
- First startup converts saved mail; downgrading requires downloading the list again. Mail links open in the appropriate browser or app.

## 0.79.3 — 2026-10-12 (Development)

- Phone mail changes send promptly and resume after interruptions. New mail appears with its notification; mail and contact changes recover from temporary conflicts.

## 0.79.1–0.79.2 — Bulk contact changes · 2026-10-10 (Development)

- Bulk contact deletion recovers from temporary conflicts; clear banners explain remaining errors.

## 0.78.0–0.79.0 — Phone contacts and startup · 2026-10-10 (Development)

- Phone copies avoid duplicate contacts and stay read-only; edit them at their source. Using Awesonix as contact provider enables two-way synchronisation instead.
- **Merge phone copies** previews duplicates and preserves email and phone values after confirmation. Ambiguous names remain for review; the phone starts in your saved appearance and language.

## 0.77.1–0.77.2 — Paired-phone access and recovery · 2026-10-10 (Development)

- Change Full, Read-only and Administration access in browser settings without pairing again. Removing read access requires pairing again.
- Calendar and contact integration reconnects after pairing; a manual reconnect control appears when needed.

## 0.76.3–0.77.0 — Event suggestions and answer language · 2026-10-10 (Development)

- Suggested events retain locations and end times without duplication. Choose an answer language for Vigil; reply drafts retain the message's language.

## 0.76.2 — 2026-10-10 (Development)

- Full phone access includes device management, account security and backups; optional Administration enables administrator changes. Sensitive changes still require password and authenticator confirmation.
- Read-only contacts display their names, and multiline task descriptions no longer prevent Tasks from opening.

## 0.76.1 — 2026-10-10 (Development)

- Vigil suggestions follow messages across folders without duplicate analysis. Suggested appointments open at the detected date and time; unusable suggestions leave other insights intact.

## 0.69.0–0.76.0 — Phone administration and security · 2026-10-09 to 2026-10-10 (Development)

- Phone administrators manage users, mailboxes, synchronisation, retention, diagnostics and storage. Sensitive changes require password and second-factor confirmation; read-only administrator phones cannot change settings.
- Account suspension revokes phones. Other administrators cannot demote, suspend or delete the founder, or reset the founder's password or authenticator.
- Backups and recovery-code saves report cancellation accurately; codes remain visible until confirmed. Sensitive fields clear when the app backgrounds; conflicting edits preserve newer settings.

## 0.65.0–0.68.0 — Account settings on the phone · 2026-10-09 (Development)

- Manage mailboxes, identities, signatures, rules, AI preferences, notifications and account security from your phone. Sensitive changes use the same checks as web.
- Export encrypted backups through Android's file picker or iOS sharing. Imports review contact and calendar sharing; conflicting settings preserve newer changes.

## 0.64.0–0.64.2 — Browser-first phone pairing · 2026-10-09 (Development)

- Pair phones with a one-use, ten-minute browser code. Temporary server failures preserve pairing and local data; local IP addresses support HTTP before 1.0.0.
- Administrators can allow up to 100 mailboxes per user, with 25 by default; existing mailboxes remain available.

## 0.57.9–0.61.0 — Vigil actions and AI improvements · 2026-10-07 to 2026-10-08 (Development)

- Vigil searches your mail, calendars, tasks and contacts and prepares changes for approval, with Undo for reversible actions. Ambiguous matches require clarification; edits preserve unspecified details.
- Standing instructions replace saved facts and migrate into backups. AI privacy settings govern cloud briefings; automatic analysis covers only recent mail received after enabling it.

## 0.57.5–0.57.8 — Mail reading and delivery · 2026-10-06 (Development)

- Phone mail opens faster, reflects actions immediately and preserves HTML formatting. Sent mail appears within minutes, including mail sent from other apps.

## 0.57.3 — 2026-10-03 (Development)

- Automatic mail analysis waits through a busy AI queue without timing out.

## 0.57.2 — 2026-10-03 (Development)

- Deleted messages stay deleted. Updating removes copies that reappeared as unread since 0.56.0.

## 0.57.1 — 2026-10-03 (Development)

- First-run and sign-in guides include screenshots; setup displays the formatted licence agreement.

## 0.57.0 — 2026-10-03 (Development)

- Phone and compact web readers offer a pinned action toolbar with a configurable Reply or Reply all button and the full message menu.
- Android Back closes dialogs before navigating, then backgrounds the app.

## 0.55.0–0.56.3 — Auto-bin and mail responsiveness · 2026-10-02 (Development)

- Schedule Auto-bin manually or with rules on web and phone. Deadlines remain visible, editable and available offline; starring and restoration protect messages.
- New mail and conversation changes appear promptly, including during simultaneous updates. Notifications open the message directly.

## 0.47.3–0.54.3 — 2026-09-10 to 2026-09-24 (Development)

- **Spam is permanently deleted after 30 days, like Bin.** Saving a finite remote-retention period starts automatic enforcement; new installations default to Never.
- Android shares calendars and address books with device apps and copies system contacts into Awesonix. Large folders open faster; browser tabs show unread counts.

## 0.45.0–0.47.2 — Offline phone workspaces · through 2026-09-10 (Development)

- Full and Read-only pairing provide phone access to Mail, Contacts, Calendar, Tasks, Agenda, settings and Vigil. Permitted edits queue offline and preserve recoverable conflicts.
- Opened mail stays offline for 30 days; starred and explicitly saved mail stays indefinitely. Protected local data survives interruptions; failed changes retain content for review.

## 0.44.5–0.44.12 — Consistent phone appearance and controls (Development)

- Phone themes, dates and controls match your preferences. Notification badges show current unread counts; notifications support individual dismissal and marking all read.

## 0.44.4 — Development

- Revoking phone data access clears protected local data and returns the phone to pairing.

## 0.44.3 — Development

- Phone About shows the correct product version, build date and source revision.

## 0.44.0–0.44.2 — Resumable AI analysis and briefings (Development)

- Analysis and briefings resume after interruptions, retaining previous insights and explaining incomplete coverage. Choose whether Vigil receives the current page as context.
- Insights stay on each message; per-email completion alerts are removed, and optional completion notifications default to off.

## 0.41.0 — Development

- The notification centre covers mail, reminders, security, synchronisation and administration. Browser and phone delivery follows configurable quiet hours, previews, sounds and badges.

## 0.39.0 — Development

- Android and iOS offer browser-approved pairing, read-only synchronisation, encrypted offline mail and attachment sharing. Review or revoke phones in browser settings.
- Protected storage secures credentials and mail; revocation or a changed server identity blocks saved data.

## 0.38.0 — Development

- Vigil offers persistent conversations, pinned context, configurable memory, opt-in briefings and actions requiring confirmation. Daily Recap and Mail Activity Briefing have independent schedules.
- Recaps resume after server restarts without duplicate summaries. Inbox mail arrives promptly during large downloads; HTML messages have clearer spacing.

## 0.31.0–0.32.0 — Setup, backups and synchronisation (Development)

- Backups include tasks, local mail, drafts, attachments, pictures and administrator settings. Installations use external MariaDB; Docker and Unraid setup is simpler.
- Connected calendars refresh hourly; new mail arrives during initial downloads, and temporary delays appear as waiting.

## 0.30.0 — Development

- In-product help includes release notes, licences and version details. First-run setup requires licence review and acceptance.

## 0.29.5 — 2026-08-27

- Mail uses Star, Unstar and Starred labels. Task suggestions and editing improve; Calendar Today opens the current month, and idle browsers recover their connection.
