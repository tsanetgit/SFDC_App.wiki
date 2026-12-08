# Error: UPSERT_ERROR_LOG

`UPSERT_ERROR_LOG` means a TSANet record (a case, note or response) couldn't be saved in Salesforce during a sync. The message says why. There are two common forms.

## Form 1: "TSANet: New Collaboration Case Notification" process failed

### What you see

| Field | Value |
|---|---|
| Context | `UPSERT_ERROR_LOG` |
| Type | `Database.Error.INVALID_FIELD` |
| Error Message | begins `Upsert FAILED on tsanetconnect__TSANetCase__c [row#n] \| externalId(tsanetconnect__Token__c)=...` and contains `CANNOT_EXECUTE_FLOW_TRIGGER: recipientIds must be active to receive a notification` |
| Created By | usually the integration user |

It often appears on the first sync after an install or upgrade, for older cases.

### What it means

When a TSANet case record is created, the package's **TSANet: New Collaboration Case Notification** flow sends a Salesforce notification:

- to the linked Case's owner, when that owner is an active user (it skips inactive owners);
- otherwise (no linked Case, or a Case owned by a queue), to the user running the sync, the one in Created By.

Salesforce refused that recipient, and the failure stopped the TSANet case from saving on that run.

### How to fix it

Check that the user in Created By (normally the integration user) is active and has a full Salesforce license ([Diagnostic Query 1](Diagnostic-Queries)), as [Package Configuration, Step 1](https://tsanet.gitbook.io/connect/documentation/salesforce-app/installation-guide/package-configuration) requires.

### How to confirm the fix

On the next sync, the same cases (same `Token__c` values in the message) should save and stop appearing. If the same cases keep failing, send TSANet the rows.

### Known issue

<!-- PROVISIONAL(tsanetgit/SFDC_App#244): describes the 2.14.0 notification flow; when #244 closes, update this section to match the fix. -->
In 2.14.0 a failed notification blocks the save. It should not. Tracked in [#244](https://github.com/tsanetgit/SFDC_App/issues/244).

## Form 2: any other message

### What you see

`Upsert FAILED on <object> [row#n] | externalId(...)=... | StatusCode=... | Fields=[...] | Message=...`, followed by the failing record.

### What it means and how to fix it

Read **StatusCode** and **Message**. A validation rule, required field, duplicate rule or flow of your own org that blocks TSANet records shows up here. Fix it, or exempt the integration user from it.

The failing record in the message contains case data. Remove customer data before you send a row to TSANet.
