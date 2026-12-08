# Error: "You don't have read permissions on the User External Credential object."

## What you see

| Field | Value |
|---|---|
| Context | whatever made the call. Usually `TSANET_QUEUEABLE_JOB_ERROR` (the scheduled sync) or `TSANET_WEBHOOK_QUEUEABLE` (webhook processing), sometimes `TSANET_WEBHOOK_DELETE` |
| Type | `System.CalloutException` |
| Error Message | `You don't have read permissions on the User External Credential object.`, sometimes followed by `\| page=0` or `\| eventType=... \| requestToken=...` |
| Created By | usually the integration user |

## What it means

Every call from Salesforce to TSANet goes through the External Credential. The user who made this call has no read access on the User External Credential object, so Salesforce refused to make the call.

## How to fix it

- **Created by the integration user:** assign the `TSANet Integration User Access` permission set to it ([Package Configuration, Step 1](https://tsanet.gitbook.io/connect/documentation/salesforce-app/installation-guide/package-configuration)). It grants this access.
- **Created by an admin, under `TSANET_WEBHOOK_DELETE`:** the admin who deleted a webhook record couldn't call TSANet. See [TSANET_WEBHOOK_DELETE](Error-TSANET_WEBHOOK_DELETE).
- **Created by an agent:** assign `TSANet Connect Permissions (Employee)` or `(Admin)`. See [SEARCH_TSANET_COMPANIES](Error-SEARCH_TSANET_COMPANIES).

## How to confirm the fix

The errors stop on the next sync, within 15 minutes. Check with [Diagnostic Query 2](Diagnostic-Queries) that the permission set is assigned, then run the error log query again after the next sync.

## Example

This error commonly appears on install or upgrade day, before the permission set is assigned, and then stops once it is. In the [case study](Case-Study-Errors-After-an-Upgrade), 14 of these rows were logged in the first afternoon of setup, and none after that day.
