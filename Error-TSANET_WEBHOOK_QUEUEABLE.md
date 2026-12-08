# Error: TSANET_WEBHOOK_QUEUEABLE, "TSANet Connect is not configured..."

## What you see

| Field | Value |
|---|---|
| Context | `TSANET_WEBHOOK_QUEUEABLE` |
| Type | `WebhookProcessingError` |
| Error Message | `TSANet Connect is not configured. Open the primary TSANet Credentials record, select a Named Credential, and make sure its External Credential principal has the client ID and secret.` |
| Created By | a Site guest user, or the integration user |

The row is logged while Salesforce processes a webhook delivery from TSANet (a new collaboration request, a note, or a status change).

## What it means

Look at **Created By**. It decides which of two very different problems you have.

### Created by a Site guest user

TSANet is still delivering events to an old **2.13 webhook**. Version 2.13 received webhooks on a public Salesforce Site, where deliveries ran as the Site guest user. Version 2.14 receives them on your My Domain URL as the integration user. The guest user can't read the 2.14 credential, so every delivery to the old webhook logs this error. Your 2.14 setup is not broken; the old subscription has to go.

### Created by the integration user

The primary credential really isn't usable. Either no Named Credential is selected on the primary TSANet Credentials record, or the `TSANetApp` principal on the External Credential has no client ID and secret.

## How to fix it

### Site guest user: remove the old 2.13 webhook

Deleting the old TSANet Credentials record does **not** remove the old webhook. Delete the webhook record itself.

1. List the webhook records with [Diagnostic Query 7](Diagnostic-Queries).
2. Identify the old one. All three of these should agree before you delete anything:
   - its **Callback URL** is a Salesforce Site domain (for example ending in `.my.salesforce-sites.com` or `.force.com`, or a custom Site domain), while the 2.14 record's Callback URL starts with your My Domain URL;
   - its **CreatedDate** is older than the 2.14 record's;
   - its **TSANet Credential** is empty or points at the old 2.13 record.
3. Write down its **Webhook Id** and Callback URL.
4. As an admin with `TSANet Connect Permissions (Admin)`, delete **only the old record** (in the Query Editor, select the row and click Delete Row). **Do not delete the 2.14 webhook** at the My Domain URL: that stops inbound delivery.

When you delete it, the package asks TSANet to remove the matching subscription, as the user who deleted it. That user must be able to call TSANet; check first that they can search for a partner company from a Case.

### Integration user: fix the credential

1. Open the primary TSANet Credentials record and check that a Named Credential is selected.
2. In Setup, Named Credentials, External Credentials, check that the `TSANetApp` principal shows Authentication Status **Configured** ([Package Configuration, 2.1](https://tsanet.gitbook.io/connect/documentation/salesforce-app/installation-guide/package-configuration)).

## How to confirm the fix

- Wait a minute, then run the error log query. A `TSANET_WEBHOOK_DELETE` row means the request to remove the subscription didn't reach TSANet; see [TSANET_WEBHOOK_DELETE](Error-TSANET_WEBHOOK_DELETE).
- No new rows created by a Site guest user should appear.
- **Ask TSANet to confirm the old subscription is gone.** Errors in your org can stop while TSANet keeps trying to deliver to the old webhook and failing. Those failed deliveries never reach Salesforce, so only TSANet can see them. Send TSANet the old Webhook Id and the Callback URL's domain.

When the old webhook is gone and nothing else uses the Salesforce Site, you can deactivate the Site and remove the TSANet access its guest user profile was given.
