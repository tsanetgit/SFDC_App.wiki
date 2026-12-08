# Capturing a Debug Log

A debug log records what Salesforce did during one transaction: queries, record saves, calls to TSANet and flows. It helps when the error log alone doesn't explain a problem. This page shows how to capture one that is actually useful.

## Before you start: what a debug log can and can't show

TSANet Connect is a **managed package**. Salesforce hides most of a managed package's internal lines from your debug logs: you see many `ENTERING_MANAGED_PKG|tsanetconnect` lines, the package's queries, record saves, callouts and flows, but often not the exception itself.

So the **error log row is the reliable record of what failed** ([Reading the Error Log](Reading-the-Error-Log)). Use the debug log to see what happened around it, and match the two by time.

## 1. Set a trace flag on the right user

The scheduled sync and webhook deliveries run as the **integration user**, so trace that user, not yourself.

1. Setup, **Debug Logs**, **New**.
2. **Traced Entity Type:** User. **Traced Entity Name:** the integration user.
3. Set **Start Date** to now and **Expiration Date** an hour or two ahead.
4. **Debug Level:** `SFDC_DevConsole` works. For more detail, create a debug level with Apex Code at `FINEST` and Callout, Database and Workflow at `INFO` or higher.
5. Save.

To trace a problem an agent sees in the UI, set the trace flag on that agent instead.

## 2. Reproduce the problem the right way

Make the exact thing that fails happen again, while the trace flag is active. The details matter:

| Problem | How to reproduce |
|---|---|
| Partner notes not posted to the Case feed | Have the partner add a **new** note |
| Partner requests not arriving | Have the partner create a **new** collaboration request |
| Sync errors | Wait for the next scheduled sync (every 15 minutes), or click Refresh on a TSANet case |
| An agent's action fails | Have the agent repeat the action |

**Watch for this trap.** The package posts a note to the Case feed only when the note is **first created** in Salesforce. A later sync that updates notes that already exist never posts to the feed, so its log shows no error even when the problem is still there.

In the [case study](Case-Study-Errors-After-an-Upgrade), the captured log showed a sync updating three existing notes with no error. The failing transaction, which created the note, ran nine seconds earlier and wasn't in the logs that were sent. Pick the log whose time matches the error row.

## 3. Find and download the log

1. Setup, **Debug Logs**. The logs are listed newest first, with the user, operation and time.
2. Find the log whose start time matches the error log row's Created Date. Several transactions can run within seconds of each other, so compare times to the second.
3. Click **Download**.

In the log, search for:

- `EXCEPTION_THROWN` and `FATAL_ERROR`, for errors;
- `DML_BEGIN`, for which records were saved (`Op:Insert` or `Op:Upsert`, and the object);
- `NAMED_CREDENTIAL_REQUEST` and `CALLOUT_RESPONSE`, for calls to TSANet and their status codes;
- `FLOW_START_INTERVIEW_BEGIN`, for flows that ran.

## 4. Before you send it

Debug logs can contain case content and customer data, for example in callout responses and record values. Remove it before you send a log to TSANet. See [Reporting an Issue to TSANet](Reporting-an-Issue-to-TSANet).

Delete the trace flag when you are done, so the integration user doesn't keep filling your log storage.
