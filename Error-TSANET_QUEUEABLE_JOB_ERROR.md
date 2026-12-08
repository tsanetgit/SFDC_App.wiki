# Error: TSANET_QUEUEABLE_JOB_ERROR

`TSANET_QUEUEABLE_JOB_ERROR` comes from the scheduled sync, which runs every 15 minutes as the integration user. The message says what went wrong. The message ends with `| page=<n>`, the page of results the sync was reading.

## "Unexpected character ('<' ..."

### What you see

| Field | Value |
|---|---|
| Type | `System.JSONException` |
| Error Message | `Unexpected character ('<' (code 60)): expected a valid value ... at input location [1,2] \| page=2` |

### What it means

TSANet, or something in front of it, returned a web page instead of data, for example during maintenance. The next sync retries.

### What to do

Nothing, if it happened once or twice. If it repeats over several hours, send TSANet the times (with your time zone) and the page numbers.

## "Unauthorized" or an OAuth token message

### What it means

TSANet rejected the client credentials. The package then unchecks **Is Connected** on the primary credential record and stops its scheduled jobs, so **syncing stops** until someone fixes it.

### How to fix it

1. Confirm with TSANet that your client ID and secret are current.
2. Enter them again on the `TSANetApp` principal of the External Credential ([Package Configuration, 2.1](https://tsanet.gitbook.io/connect/documentation/salesforce-app/installation-guide/package-configuration)).
3. Log in as the integration user, open the primary TSANet Credentials record, uncheck **Is Primary** and save, then check it again and save. That reconnects the record and schedules the jobs again.

### How to confirm the fix

[Diagnostic Queries](Diagnostic-Queries) 5 and 6: the record shows **Is Connected**, and four `TSANetScheduledJob` jobs are scheduled.

## "You don't have read permissions on the User External Credential object."

See [User External Credential permission](Error-User-External-Credential-Permission).
