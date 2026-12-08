# Diagnostic Queries

These queries are read-only: they change nothing. Run them in the Developer Console Query Editor or Workbench, before and after a fix. Replace `<integration user>` with the integration user's full name, as it appears on its user record.

The **integration user** is the user you created in [Package Configuration, Step 1](https://tsanet.gitbook.io/connect/documentation/salesforce-app/installation-guide/package-configuration). The scheduled sync and webhook deliveries run as this user, so most problems trace back to it.

## 1. License, profile and status

```sql
SELECT Name, Username, IsActive, Profile.Name, Profile.UserLicense.Name
FROM User WHERE Name = '<integration user>'
```

**Expect:** `IsActive` true, and a license of `Salesforce`. A license of `Salesforce Integration` is not enough: the package can't post partner notes to the Case feed with it.

## 2. TSANet permission sets

```sql
SELECT PermissionSet.Label FROM PermissionSetAssignment
WHERE Assignee.Name = '<integration user>' AND PermissionSet.NamespacePrefix = 'tsanetconnect'
```

**Expect:** `TSANet Integration User Access`.

## 3. Can it create Cases?

```sql
SELECT Parent.Label, Parent.IsOwnedByProfile, PermissionsRead, PermissionsCreate
FROM ObjectPermissions
WHERE SobjectType = 'Case' AND ParentId IN
      (SELECT PermissionSetId FROM PermissionSetAssignment WHERE Assignee.Name = '<integration user>')
```

**Expect:** `PermissionsCreate` true on at least one row, usually the profile's (`IsOwnedByProfile` true). The TSANet Integration User Access permission set grants Case read only, and the package checks for Case create before it posts a partner note to the Case feed.

## 4. Does it have Chatter?

```sql
SELECT Label, IsOwnedByProfile, PermissionsChatterInternalUser
FROM PermissionSet
WHERE Id IN (SELECT PermissionSetId FROM PermissionSetAssignment WHERE Assignee.Name = '<integration user>')
```

**Expect:** `PermissionsChatterInternalUser` true on at least one row. Case feed posts are Chatter posts, so a user without Chatter can't create them.

## 5. The credential records

```sql
SELECT Name, tsanetconnect__isPrimary__c, tsanetconnect__isConnected__c,
       tsanetconnect__NamedCredential__c, tsanetconnect__CompanyName__c, CreatedBy.Name
FROM tsanetconnect__TSANet_Credentials__c
```

**Expect:** exactly one record with **Is Primary** and **Is Connected** both true, a Named Credential selected, and Created By the integration user. A leftover 2.13 record should be gone (see [Case Study: Errors After an Upgrade](Case-Study-Errors-After-an-Upgrade)).

## 6. The sync jobs

```sql
SELECT CronJobDetail.Name, State, NextFireTime, CreatedBy.Name
FROM CronTrigger WHERE CronJobDetail.Name LIKE 'TSANetScheduledJob%'
```

**Expect:** four jobs, named `TSANetScheduledJob - <credential record Id> - 00`, `15`, `30` and `45`, all with the primary record's Id and created by the integration user. Jobs with any other record Id belong to an old credential record and should be deleted.

## 7. The webhook records

```sql
SELECT Id, Name, tsanetconnect__WebhookId__c, tsanetconnect__CallbackUrl__c,
       tsanetconnect__Active__c, tsanetconnect__TSANetCredential__c, CreatedDate
FROM tsanetconnect__TSANetWebhook__c
ORDER BY CreatedDate
```

**Expect:** one active webhook whose Callback URL starts with your My Domain URL (Setup, My Domain) and ends with `/services/apexrest/tsanetconnect/webhook`. A record whose Callback URL is a Salesforce Site domain is a leftover from 2.13; see [TSANET_WEBHOOK_QUEUEABLE](Error-TSANET_WEBHOOK_QUEUEABLE) to remove it.

## 8. Can it see a specific Case?

Run this for a Case linked to a collaboration case where the feed post failed. Use the integration user's Id from query 1 and the Case Id.

```sql
SELECT RecordId, HasReadAccess, HasEditAccess
FROM UserRecordAccess
WHERE UserId = '<integration user Id>' AND RecordId = '<Case Id>'
```

**Expect:** `HasReadAccess` true. If it is false, the integration user can't see that Case, usually because Case sharing is Private and no sharing rule includes it. See [TSANET_NOTE_FEED_ITEM_ERROR](Error-TSANET_NOTE_FEED_ITEM_ERROR), step 4.

## Checks you do in Setup

- **Named Credential:** in Setup, Named Credentials, External Credentials, open the TSANet external credential. The `TSANetApp` principal should show Authentication Status **Configured** ([Package Configuration, 2.1](https://tsanet.gitbook.io/connect/documentation/salesforce-app/installation-guide/package-configuration)).
- **External Client App:** Client Credentials flow enabled, and Run As set to the integration user ([Package Configuration, 3.2](https://tsanet.gitbook.io/connect/documentation/salesforce-app/installation-guide/package-configuration)).
- **Case sharing:** Setup, Sharing Settings, the default internal access for Case. If it is Private, check that a sharing rule gives the integration user access to the Cases it posts to.
- **Partner search:** as an agent with the `TSANet Connect Permissions (Employee)` permission set, open a Case and search for a partner company. Results mean calls from Salesforce to TSANet work for that user.
