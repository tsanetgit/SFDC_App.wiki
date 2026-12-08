# Case Study: Errors After an Upgrade

This is a real troubleshooting session, with identifying details removed. A member upgraded a sandbox from version 2.13 to 2.14 and then saw a long list of errors. It is a good example of how one upgrade can produce several unrelated problems at once, and of how to tell them apart.

## The report

The member's admin exported about 100 rows from the error log covering the first week after the upgrade, and asked what was wrong.

## Step 1: summarize the log

Grouping the rows by Context, Created By, and first and last seen ([Reading the Error Log](Reading-the-Error-Log)) gave this picture:

| Context | Message (short) | Created by | Last seen |
|---|---|---|---|
| `TSANET_NOTE_FEED_ITEM_ERROR` | No access to entity | Integration user | **Day 8, still happening** |
| `TSANET_WEBHOOK_QUEUEABLE` | TSANet Connect is not configured... | Site guest user | Day 2 |
| `TSANET_QUEUEABLE_JOB_ERROR` and `TSANET_WEBHOOK_QUEUEABLE` | You don't have read permissions on the User External Credential object | Integration user | Day 1 |
| `SEARCH_TSANET_COMPANIES` | We couldn't access the credential(s)... | An agent | Day 1 |
| `CREATE_TSANET_COLLABORATION_REQUEST` | Invalid email address: ...invalid | An agent | Day 1 |
| `UPSERT_ERROR_LOG` | recipientIds must be active to receive a notification | Integration user | Day 1 |
| `TSANET_QUEUEABLE_JOB_ERROR` | Unexpected character ('<' ... | Integration user | Day 2, once |

## Step 2: separate history from current problems

Most contexts stopped on the first day, while permissions and credentials were being set up. Those needed nothing further:

- **User External Credential errors** stopped once the integration user had its permission set. See [this page](Error-User-External-Credential-Permission).
- **Partner search errors** stopped once the agent had `TSANet Connect Permissions (Employee)`. See [SEARCH_TSANET_COMPANIES](Error-SEARCH_TSANET_COMPANIES).
- **The single "Unexpected character" error** was a one-off bad response, and the next sync retried. See [TSANET_QUEUEABLE_JOB_ERROR](Error-TSANET_QUEUEABLE_JOB_ERROR).

Only one context was still being logged a week later: `TSANET_NOTE_FEED_ITEM_ERROR`.

## Step 3: look past the error log

Some contexts had stopped but still pointed at something unfinished, and comparing with TSANet's own logs turned up problems the org couldn't see:

1. **An old 2.13 webhook was still subscribed.** The Site guest user errors stopped on Day 2, but not because the webhook was removed. TSANet's deliveries to the old Salesforce Site began failing authentication, and failed deliveries never reach Salesforce, so the org stopped logging them. TSANet was still sending every event to the old webhook. Fix: delete the old webhook record. See [TSANET_WEBHOOK_QUEUEABLE](Error-TSANET_WEBHOOK_QUEUEABLE).
2. **Another org was still running 2.13.** TSANet saw the member's API account trying to log in with a username and password every 15 minutes, and failing each time. Version 2.14 never logs in that way, so another org (a second sandbox) still had the 2.13 package or its scheduled jobs. Fix: upgrade that org, or abort its TSANet scheduled jobs. See [Problems With No Error Row](Problems-With-No-Error-Row).
3. **Sandbox emails ended in .invalid.** A sandbox refresh had added `.invalid` to every user's email, so TSANet rejected new collaboration requests. TSANet temporarily allowed the `.invalid` domain so testing could continue, but the lasting fix is to correct the user emails. See [CREATE_TSANET_COLLABORATION_REQUEST](Error-CREATE_TSANET_COLLABORATION_REQUEST).
4. **Notification failures on the first sync.** A few older cases failed to save because the notification flow had no valid recipient. See [UPSERT_ERROR_LOG](Error-UPSERT_ERROR_LOG).

## Step 4: work the error that is still happening

`TSANET_NOTE_FEED_ITEM_ERROR` kept appearing as new TSANet notes arrived: the notes synced, but none were posted to the Case feed.

The member captured debug logs during a call and sent them. They showed a clean sync with no error. The reason: the captured transaction updated three notes that already existed, and the package posts to the Case feed only when a note is first created. The failing transaction had run nine seconds earlier and wasn't in the logs that were sent. See [Capturing a Debug Log](Capturing-a-Debug-Log).

`System.NoAccessException: No access to entity`, created by the integration user, means Salesforce refused the integration user access when the package tried to post to the Case feed. Working through [the error page](Error-TSANET_NOTE_FEED_ITEM_ERROR) on two calls with the member:

1. **License:** the integration user already had a full Salesforce license, so that was ruled out.
2. **Case object permissions:** the member's own permission set for the integration user had no access to Case at all. Read and Create on Case were added, and later Edit.
3. **Case record access:** Case sharing was Private, so a sharing rule shared the relevant Cases with a public group containing the integration user.

**The error continued after all three changes.** It appeared when a case moved to Accepted, which the member's own automation did when an agent added a comment. At the time of writing, this is still being investigated with the member, and this page will be updated with the outcome.

## Lessons

- **Summarize first, then read rows.** A hundred rows were really one current problem plus setup history.
- **Created By tells you the path.** A Site guest user pointed straight at the old webhook.
- **Errors stopping is not the same as fixed.** The old webhook stopped logging errors in the org while TSANet kept delivering to it.
- **Ask TSANet to check its side.** Failed webhook deliveries and old password logins never reach your org.
- **Capture the transaction that fails.** For notes, that means a new note, and a log whose time matches the error row.
- **Check record access, not only permissions.** With Private sharing, a user can hold every object permission and still not see the record it writes to.
- **Find out what your own automation does.** When an error lines up with a step your own flows perform, such as accepting a case, include those flows and the user they run as when you report it.
- **Confirm the fix by the outcome** the user cares about, such as the feed post appearing, not only by the errors stopping.
