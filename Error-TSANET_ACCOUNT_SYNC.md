# Error: TSANET_ACCOUNT_SYNC

## What you see

A row with Context `TSANET_ACCOUNT_SYNC`, usually right after a TSANet Credentials record was created or marked **Is Primary**. **Is Connected** stays unchecked on the record, and no `TSANetScheduledJob` jobs appear in Setup, Scheduled Jobs.

## What it means

The first sync after a credential record became primary failed, so the package never connected it or scheduled its jobs. The message says why:

| Message | Cause |
|---|---|
| `TSANet Connect is not configured...` | No Named Credential is selected on the record. |
| `You don't have read permissions on the User External Credential object.` | The integration user is missing `TSANet Integration User Access`. |
| Unauthorized, or an OAuth token message | The client ID or secret on the `TSANetApp` principal is wrong or expired. |

## How to fix it

1. Fix the cause in the table above ([Package Configuration, Steps 1 and 2](https://tsanet.gitbook.io/connect/documentation/salesforce-app/installation-guide/package-configuration)).
2. Log in as the integration user, open the record, uncheck **Is Primary** and save, then check it again and save.

Create and reconnect the record as the integration user. The record's owner is the user the scheduled jobs run as.

## How to confirm the fix

[Diagnostic Queries](Diagnostic-Queries) 5 and 6: **Is Connected** is checked, and four jobs named after the record's Id are scheduled, created by the integration user.
