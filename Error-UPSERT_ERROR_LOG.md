# Error: UPSERT_ERROR_LOG

`UPSERT_ERROR_LOG` means a TSANet record (a case, note or response) couldn't be saved in Salesforce during a sync. The message says why. There are three common forms.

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

## Form 2: "fields being inaccessible", after an agent or automation action

### What you see

| Field | Value |
|---|---|
| Context | `UPSERT_ERROR_LOG` |
| Type | `Database.Error.CANNOT_INSERT_UPDATE_ACTIVATE_ENTITY` |
| Error Message | begins `Upsert FAILED on tsanetconnect__TSANetCase__c` or `tsanetconnect__TSANetNote__c`, and contains `Message=Operation failed due to fields being inaccessible on Sobject ...` |
| Created By | the agent or automation user who took the action, not the integration user |

The rows come in a group a few seconds after the action: one for the TSANet case, and one for each of its notes. For example, after an automation user accepted an inbound case:

```
Upsert FAILED on tsanetconnect__TSANetCase__c [row#0] | externalId(tsanetconnect__Token__c)=... | StatusCode=CANNOT_INSERT_UPDATE_ACTIVATE_ENTITY | Fields=[tsanetconnect__DocumentName__c,tsanetconnect__DocumentId__c] | Message=Operation failed due to fields being inaccessible on Sobject tsanetconnect__TSANetCase__c ...
Upsert FAILED on tsanetconnect__TSANetNote__c [row#0] | externalId(tsanetconnect__Token__c)=... | StatusCode=CANNOT_INSERT_UPDATE_ACTIVATE_ENTITY | Fields=[tsanetconnect__Type__c,tsanetconnect__Direction__c,tsanetconnect__CompanyId__c] | Message=Operation failed due to fields being inaccessible on Sobject tsanetconnect__TSANetNote__c ...
```

In 2.14.0 the fields named are usually the five added in 2.14: `DocumentId__c` and `DocumentName__c` on TSANet Case, and `Type__c`, `Direction__c` and `CompanyId__c` on TSANet Note.

### What it means

The action itself reached TSANet. What failed is the step after it: the package fetches the case from TSANet and saves it and its notes in Salesforce, so the TSANet case record may not show the new status and the new notes may be missing.

That step runs after a user accepts, rejects or closes a TSANet case, requests or sends more information, adds a note, creates a collaboration request, or changes the owner or response. It runs as the user who took the action, so Salesforce applies that user's field access.

In 2.14, field access to TSANet Case and Note records moved into the `TSANet Integration User Access` permission set. `TSANet Connect Permissions (Employee)` and `TSANet Connect Permissions (Admin)` no longer grant it. A user or automation that relies on those sets, or on access set up for 2.13, can't write the fields added in 2.14.

### How to fix it

For each user or automation that takes these actions:

- **Automation user:** assign it `TSANet Integration User Access`, or run the automation as the integration user.
- **Agent or admin:** grant Read and Edit on the fields named in `Fields=[...]`, on the profile or in a permission set of your own. For 2.14.0 that is the five fields above.

To see which of those fields a user can edit, through its profile and permission sets (replace the user Id):

```sql
SELECT Field, PermissionsRead, PermissionsEdit, Parent.Name
FROM FieldPermissions
WHERE ParentId IN (SELECT PermissionSetId FROM PermissionSetAssignment WHERE AssigneeId = '005XXXXXXXXXXXXXXX')
AND Field IN ('tsanetconnect__TSANetCase__c.tsanetconnect__DocumentId__c',
              'tsanetconnect__TSANetCase__c.tsanetconnect__DocumentName__c',
              'tsanetconnect__TSANetNote__c.tsanetconnect__Type__c',
              'tsanetconnect__TSANetNote__c.tsanetconnect__Direction__c',
              'tsanetconnect__TSANetNote__c.tsanetconnect__CompanyId__c')
```

A field missing from the results, or with `PermissionsEdit` false everywhere, is one the user can't write.

### How to confirm the fix

Repeat the action on a test case, for example accept a new inbound test case. There should be no new rows, the TSANet case record should show the new status, and its notes should appear. If records that failed earlier are still out of date after the next sync, send TSANet the rows.

### Known issue

<!-- PROVISIONAL(tsanetgit/SFDC_App#248): describes 2.14.0 behavior; when #248 closes, update this section to match the fix. -->
This is a regression in 2.14.0: in 2.13 the Employee and Admin permission sets granted this field access. Tracked in [#248](https://github.com/tsanetgit/SFDC_App/issues/248). The fix above still applies.

## Form 3: any other message

### What you see

`Upsert FAILED on <object> [row#n] | externalId(...)=... | StatusCode=... | Fields=[...] | Message=...`, followed by the failing record.

### What it means and how to fix it

Read **StatusCode** and **Message**. A validation rule, required field, duplicate rule or flow of your own org that blocks TSANet records shows up here. Fix it, or exempt the integration user from it.

The failing record in the message contains case data. Remove customer data before you send a row to TSANet.
